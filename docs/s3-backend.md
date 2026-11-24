# S3 backend (Cloudflare R2, Backblaze B2)

With `Cache:Backend` set to `S3`, cache entries live in a bucket instead of on disk. Any S3-compatible store works. This page covers Cloudflare R2 and Backblaze B2. MinIO works with `ForcePathStyle=true`. `MaxBytes`, `MaxIdle` and the janitor behave the same as on disk.

- **Objects:** `<Prefix>media/<id>` holds the audio, with its `Content-Type`. `<Prefix>access/<id>` is an empty marker whose timestamp is the last access, because object stores don't track reads.
- **Hits:** `/bestAudio` returns a presigned bucket URL valid for 6 hours, so the audio never passes through ytp. `/audio/<id>` redirects to the same URL. With `PresignedUrls=false`, ytp streams the object itself, and range requests are passed through to the bucket.
- **Bucket access:** keep the bucket private. Clients only ever get presigned URLs.
- **API calls:** the API key check runs before any bucket call, so requests without a key cost nothing.

## Settings

| `Cache:S3` setting | Default | Meaning |
|---|---|---|
| `ServiceUrl` | – | S3 endpoint **without the bucket name**, e.g. `https://<account-id>.r2.cloudflarestorage.com` or `https://s3.eu-central-003.backblazeb2.com` |
| `Region` | `us-east-1` | Signing region: `auto` for R2; for B2 the middle part of the endpoint |
| `Bucket` | – | Bucket name |
| `AccessKeyId`, `SecretAccessKey` | – | Credentials. Set them from the environment, never in a JSON file |
| `Prefix` | empty | Prefix for all objects, e.g. `ytp/`, so the bucket can be shared |
| `PresignedUrls` | `true` | Give clients presigned bucket URLs; `false` streams through ytp |
| `AccessUpdateInterval` | `01:00:00` | Rewrite an entry's access marker at most this often |
| `ForcePathStyle` | `false` | Bucket in the URL path; needed for MinIO |

Where each kind of setting goes (JSON file or environment) is explained in [Configuration](configuration.md).

## Cloudflare R2

### 1. Create the bucket

In the Cloudflare dashboard open **R2 Object Storage** → **Create bucket**.

- *Name:* e.g. `power-cast`.
- *Location:* **Automatic**, or a location hint near the server. Pick a jurisdiction (e.g. EU) only if you need one, because it changes the endpoint (see step 3).
- *Default storage class:* **Standard**. Infrequent Access charges for every read and has a 30-day minimum, and the free tier covers Standard only.
- Keep the bucket **private**: in the bucket's *Settings*, leave *Public Development URL* (r2.dev) disabled and add no custom domain.
- No versioning or lifecycle settings are needed. R2 keeps no old versions, and ytp's janitor handles eviction. Don't add a lifecycle rule that deletes objects under the prefix, or entries will vanish from under ytp.

### 2. Create an API token

On the R2 overview page open **Manage API tokens** → **Create Account API token** (or a User API token).

- *Permissions:* **Object Read & Write**.
- *Specify bucket(s):* **Apply to specific buckets only** → the bucket from step 1.
- *TTL:* forever, or a date by which you will rotate it.

After creating it, copy the **Access Key ID** and the **Secret Access Key**. The secret is shown only once.

### 3. Find the endpoint

The token page and the bucket's *Settings* show the S3 API URL, e.g. `https://<account-id>.r2.cloudflarestorage.com/power-cast`. `ServiceUrl` is that URL **without** the `/power-cast` part. A bucket in the EU jurisdiction uses `https://<account-id>.eu.r2.cloudflarestorage.com`.

### 4. Configure ytp

`appsettings.Production.json` next to the binary:

```json
{
  "Cache": {
    "Backend": "S3",
    "MaxBytes": 9663676416,
    "S3": {
      "ServiceUrl": "https://<account-id>.r2.cloudflarestorage.com",
      "Region": "auto",
      "Bucket": "power-cast",
      "Prefix": "ytp/"
    }
  }
}
```

`MaxBytes` is 9 GiB, under the 10 GB free tier. Put the credentials in the service's env file (on a server, `/etc/ytp/ytp.env`; see [Server setup](server.md)):

```ini
Cache__S3__AccessKeyId=<Access Key ID>
Cache__S3__SecretAccessKey=<Secret Access Key>
```

All settings can also go in the env file instead of the JSON file, e.g. `Cache__Backend=S3`, `Cache__S3__Region=auto`.

### 5. Check it

Restart ytp. The log shows `S3 cache at https://<account-id>.r2.cloudflarestorage.com/power-cast/ytp/`. Then prefetch a video and list the cache:

```bash
curl -H "X-Api-Key: $YTP_KEY" -H 'Content-Type: application/json' -d '["jNQXAC9IVRw"]' http://localhost:497/prefetch
```

```bash
curl -H "X-Api-Key: $YTP_ADMIN_KEY" http://localhost:497/cache
```

After the log shows `Cached jNQXAC9IVRw`, `/cache` lists the entry, and `/bestAudio?v=jNQXAC9IVRw` returns a `…r2.cloudflarestorage.com/…` URL.

In the dashboard, the bucket's **Objects** tab shows `ytp/media/` and `ytp/access/` right away. The *Metrics* graphs (storage, operations) lag by hours and stay empty while the bucket is empty. Use the Objects tab to confirm uploads.

### R2 free tier

Per month, Standard storage class:

- Storage: 10 GB-month.
- Class A operations (writes, lists): 1 million. ytp uses them for uploads, access-marker rewrites and janitor listings.
- Class B operations (reads, `HEAD`): 10 million. ytp uses one `HEAD` per `/bestAudio` hit and per ID in `/prefetch`. Each play of a presigned URL is a `GET`, and seeking adds more.
- Egress: free, so playback through presigned URLs costs no traffic.

With these allowances, the default `CleanupInterval` of 10 minutes is fine.

## Backblaze B2

1. Create a **private** bucket. Under *Lifecycle Settings* choose **Keep only the last version of the file**. B2 keeps every version by default, so without this, deleted or evicted entries and rewritten access markers keep using storage.
2. Create an application key restricted to that bucket with read and write access. Its *keyID* is the access key and its *applicationKey* is the secret.
3. Take the endpoint from the bucket details, e.g. `s3.eu-central-003.backblazeb2.com`. The middle part, `eu-central-003`, is the region.
4. Configure ytp. `appsettings.Production.json`:

```json
{
  "Cache": {
    "Backend": "S3",
    "MaxBytes": 9663676416,
    "CleanupInterval": "01:00:00",
    "S3": {
      "ServiceUrl": "https://s3.eu-central-003.backblazeb2.com",
      "Region": "eu-central-003",
      "Bucket": "my-ytp-cache"
    }
  }
}
```

   The env file holds the credentials:

```ini
Cache__S3__AccessKeyId=<keyID>
Cache__S3__SecretAccessKey=<applicationKey>
```

### B2 free tier

- Storage: 10 GB.
- Download traffic: free up to 3× the stored amount per month.
- Daily free API calls: 2,500 class B (`HEAD`/`GET`) and 2,500 class C (list). Uploads and deletes are free.
- What ytp uses:
  - Each janitor run lists the bucket, which costs class C calls; hence the hourly `CleanupInterval` above.
  - Each `/bestAudio` hit and each ID in `/prefetch` costs one `HEAD` (class B), and so does each `/audio` request with `PresignedUrls=false`.
  - After a restart, each entry costs one extra `HEAD` the first time it's listed.

The default rate limits allow far more than 2,500 class B calls a day. If a key is shared widely, lower `RateLimit:LookupsPerMinute` and `RateLimit:PrefetchesPerMinute`.

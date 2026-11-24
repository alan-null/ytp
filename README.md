# ytp

`ytp` is a small HTTP proxy around [yt-dlp](https://github.com/yt-dlp/yt-dlp). It resolves a YouTube video ID to a playable best-audio URL. Audio can be pre-downloaded into a local cache and served by `ytp` itself.

```
GET http://<host>:497/bestAudio?v=<videoId>
X-Api-Key: <key>
-> { "url": "https://..." }
```

- **Cached:** the URL points at `ytp`'s own `/audio/<videoId>?exp=...&sig=...`, a signed link that works without the key (see [Access control](#access-control)). With the [S3 backend](docs/s3-backend.md) it is a presigned bucket URL instead.
- **Not cached:** the URL is a direct googlevideo URL (kept in memory while it stays valid), the same as a plain proxy. When yt-dlp fails, or YouTube offers only an HLS (m3u8) playlist and no direct audio file, the response is `502`, never a URL.

Audio is cached only on demand, through `POST /prefetch`. Setting `Cache:DownloadOnMiss` to `true` also queues a background download after each miss.

## Documentation

- [Configuration](docs/configuration.md): settings files, environment variables, running locally
- [Server setup](docs/server.md): yt-dlp, install, systemd service, upgrades, reverse proxy
- [S3 backend](docs/s3-backend.md): Cloudflare R2 and Backblaze B2 setup
- [Publishing and releases](docs/releases.md): publish script, CI, cutting a release

## Endpoints

| Method | Path | Access | Description |
|---|---|---|---|
| `GET` | `/bestAudio?v=<id>` | key | Playable URL as `{ "url": ... }`. `503` when all yt-dlp lookup slots stay busy |
| `GET`, `HEAD` | `/audio/<id>` | key or signed link | Cached audio; supports HTTP `Range` (seeking). `404` when not cached |
| `POST` | `/prefetch` | key | JSON array of IDs to download in the background (max 500). Returns `202` with the IDs grouped as `queued`, `alreadyQueued`, `cached`, `invalid`, `queueFull` |
| `GET` | `/cache` | admin key | Cache entries, total size and pending download count |
| `DELETE` | `/cache/<id>` | admin key | Remove an entry (`204`, or `404` when missing) |

IDs must be 11-character YouTube video IDs (`[A-Za-z0-9_-]`).

```bash
curl -H "X-Api-Key: $YTP_KEY" -H 'Content-Type: application/json' -d '["dQw4w9WgXcQ"]' http://localhost:497/prefetch
```

## Access control

Every request needs an API key in the `X-Api-Key` header, unknown paths included. A missing or wrong key gets `401`; a regular key on an admin endpoint gets `403`. `ytp` refuses to start without at least one key, and rejects keys shorter than 32 characters.

The `/audio` links returned by `/bestAudio` carry an HMAC signature and an expiry instead, because media players usually cannot send headers. A link is valid for that one video ID only, and the key never appears in a URL.

| Setting | Default | Meaning |
|---|---|---|
| `Auth:Keys` | none | Keys for `/bestAudio`, `/prefetch` and `/audio` |
| `Auth:AdminKeys` | none | Keys that can also use `/cache`. Optional; without one, `/cache` is closed |
| `Auth:SigningKey` | random per start | Secret for `/audio` links (32+ characters). Set it so links survive a restart |
| `Auth:AudioLinkLifetime` | `06:00:00` | How long an `/audio` link stays valid |

Set keys from the environment (`Auth__Keys__0`, `Auth__AdminKeys__0`, `Auth__SigningKey`), not from a JSON file; see [Configuration](docs/configuration.md). `appsettings.Development.json` has fixed, non-secret keys for local runs.

### Rate limits

Over the limit, the response is `429` with `Retry-After`.

| Setting | Default | Meaning |
|---|---|---|
| `RateLimit:PerIpPerMinute` | `300` | All requests from one client IP, including ones with a wrong key |
| `RateLimit:LookupsPerMinute` | `30` | `/bestAudio` calls per key |
| `RateLimit:PrefetchesPerMinute` | `5` | `/prefetch` calls per key |
| `YtDlp:MaxConcurrentLookups` | `4` | yt-dlp URL lookups running at once across all clients; a request that waits more than 10 s for a slot gets `503` |

Request bodies are limited to 64 KiB.

With the S3 backend, requests cost bucket API calls; see [free-tier limits](docs/s3-backend.md#b2-free-tier) before sharing a key widely.

### TLS and reverse proxy

`ytp` speaks plain HTTP. Outside a trusted LAN, put it behind a TLS reverse proxy; see [Server setup](docs/server.md#tls-and-reverse-proxy).

## yt-dlp

| Setting | Default | Meaning |
|---|---|---|
| `YtDlp:Path` | `yt-dlp` | A bare name is looked up on `PATH`, as a shell does. A path containing `/` is used as given, e.g. `/usr/local/bin/yt-dlp` |

No other locations are searched (not the working directory or the binary's directory). The resolved path and version are logged at startup (`Using yt-dlp <path> (<version>)`). Install yt-dlp where executables normally live (e.g. `/usr/local/bin`) and keep a single copy.

Keep yt-dlp current: an old version fails on every lookup and download. See [Server setup](docs/server.md#1-install-yt-dlp).

## Cache

The cache is stored on local disk as `<id>.data` plus an `<id>.json` metadata sidecar. Writes are atomic (temp file + rename). A background janitor removes entries idle longer than `MaxIdle`, then the least recently used until the cache is under `MaxBytes`. Settings live in the `Cache` section (see [Configuration](docs/configuration.md)).

| Setting | Default | Meaning |
|---|---|---|
| `Backend` | `FileSystem` | `FileSystem` (local disk) or `S3` (Cloudflare R2, Backblaze B2 or another S3-compatible bucket, see [S3 backend](docs/s3-backend.md)) |
| `Directory` | `cache` | Cache directory. Services should set an absolute path, e.g. `/var/cache/ytp`; a relative path resolves against the working directory |
| `MaxBytes` | 5 GiB | Size the janitor trims down to |
| `MaxIdle` | `30.00:00:00` | Entries not read for this long are evicted |
| `CleanupInterval` | `00:10:00` | How often the janitor runs |
| `DownloadOnMiss` | `false` | Also queue a background download when `/bestAudio` misses |
| `MaxConcurrentDownloads` | `2` | Parallel yt-dlp downloads |
| `QueueCapacity` | `1000` | Pending downloads accepted before `/prefetch` reports `queueFull` |
| `PublicBaseUrl` | derived from request | Base URL for `/audio` links, e.g. behind a reverse proxy |

Storage sits behind `IStreamCache` (`ytp/Cache/IStreamCache.cs`), with two implementations: `FileSystemStreamCache` and `S3StreamCache`.

With `Backend` set to `S3`, entries live in a private bucket and clients get presigned bucket URLs. Setup for Cloudflare R2 and Backblaze B2: [S3 backend](docs/s3-backend.md).

## Build

Needs the .NET 10 SDK (the project targets `net10.0`).

```bash
dotnet build ytp.sln -c Release
```

Run locally on port 5497 with the development keys:

```bash
Kestrel__Endpoints__Http__Url=http://127.0.0.1:5497 dotnet run --project ytp
```

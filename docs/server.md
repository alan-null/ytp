# Server setup

Runs ytp as a systemd service on Linux (Debian/Ubuntu or another glibc distribution). The binary is self-contained, so no .NET installation is needed.

## 1. Install yt-dlp

Use the standalone release binary, which can update itself. Distribution packages (e.g. `apt install yt-dlp`) usually lag behind and can't use `-U`.

```bash
sudo curl -L -o /usr/local/bin/yt-dlp https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp && sudo chmod +x /usr/local/bin/yt-dlp
```

Keep it current. YouTube changes often, and an old version fails on every lookup and download, e.g. with `ERROR: [youtube] <id>: The page needs to be reloaded.` Then `/bestAudio` misses return `502` and prefetches log `Download of <id> failed`. To update:

```bash
sudo yt-dlp -U
```

ytp looks up `yt-dlp` on `PATH` (or uses `YtDlp:Path`) and logs the version at startup: `Using yt-dlp <path> (<version>)`.

## 2. Download a release

Pick the archive for the machine: `uname -m` `x86_64` → `linux-x64`, `aarch64` → `linux-arm64`.

If the repository is private, downloads need a token: use a fine-grained personal access token limited to this repository with **Contents: read-only**.

```bash
export GH_TOKEN=<token>
gh release download --repo alan-null/YT-DLP-Proxy -p "ytp-linux-x64.tar.gz" -p SHA256SUMS
```

```bash
sha256sum --ignore-missing -c SHA256SUMS
```

Without a tag argument, `gh release download` takes the latest non-pre-release.

## 3. Install

Create a system user, then unpack into `/opt/ytp`. The files stay owned by root, so the service can't modify its own binary.

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin ytp
```

```bash
sudo mkdir -p /opt/ytp && sudo tar -xzf ytp-linux-x64.tar.gz -C /opt/ytp
```

## 4. Configure

Settings are described in [Configuration](configuration.md). Put plain settings in `/opt/ytp/appsettings.Production.json`. Upgrades leave that file alone. For the bucket settings, see [S3 backend](s3-backend.md).

Secrets go in an env file that only root can read. systemd reads it as root before starting ytp as the `ytp` user.

```bash
sudo mkdir -p /etc/ytp && sudo install -m 600 -o root -g root /dev/null /etc/ytp/ytp.env && sudo nano /etc/ytp/ytp.env
```

```ini
Auth__Keys__0=<user key>
Auth__AdminKeys__0=<admin key>
Auth__SigningKey=<secret>
# only with the S3 backend
Cache__S3__AccessKeyId=<access key id>
Cache__S3__SecretAccessKey=<secret access key>
# only with the FileSystem backend
Cache__Directory=/var/cache/ytp
```

Generate each key with `openssl rand -base64 32`. Without a fixed `Auth__SigningKey`, signed `/audio` links stop working after every restart.

## 5. Create the service

`/etc/systemd/system/ytp.service`:

```ini
[Unit]
Description=ytp
After=network-online.target
Wants=network-online.target

[Service]
User=ytp
Group=ytp
WorkingDirectory=/opt/ytp
ExecStart=/opt/ytp/ytp
EnvironmentFile=/etc/ytp/ytp.env
# creates /var/cache/ytp owned by the ytp user (FileSystem backend)
CacheDirectory=ytp
# lets ytp listen on port 497 without root
AmbientCapabilities=CAP_NET_BIND_SERVICE
NoNewPrivileges=true
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

`AmbientCapabilities` replaces `setcap` on the binary. A capability set with `setcap` is lost each time a new release replaces the file.

Start the service now and at every boot:

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now ytp
```

## Operating

Follow the log:

```bash
journalctl -u ytp -f
```

ytp reads its settings only when it starts. After editing `ytp.env` or `appsettings.Production.json`, restart it:

```bash
sudo systemctl restart ytp
```

List the names of the variables the running service received, without printing their values:

```bash
sudo cat /proc/$(systemctl show -p MainPID --value ytp)/environ | tr '\0' '\n' | cut -d= -f1 | grep -E '^(Auth|Cache|YtDlp)'
```

Upgrade: download a release as in step 2, then unpack it over the old one and restart. This overwrites `appsettings.json`; `appsettings.Production.json` and `/etc/ytp/ytp.env` stay as they are. Compare `/opt/ytp/VERSION` with the release to see whether an update is needed.

```bash
sudo tar -xzf ytp-linux-x64.tar.gz -C /opt/ytp && sudo systemctl restart ytp
```

## Port

ytp listens on port 497. To use another port, set a Kestrel endpoint, e.g. in `ytp.env`. It replaces the built-in `*:497`:

```ini
Kestrel__Endpoints__Http__Url=http://127.0.0.1:5497
```

## TLS and reverse proxy

ytp speaks plain HTTP, so anyone on the network path can read a key. Outside a trusted LAN, put it behind a TLS reverse proxy (e.g. Caddy: `ytp.example.com { reverse_proxy 127.0.0.1:497 }`), firewall port 497, and set `Cache:PublicBaseUrl` to the public `https://` address.

The client IP (for per-IP limits) and scheme are taken from `X-Forwarded-For` / `X-Forwarded-Proto` only when the request comes from loopback or an address in `Proxy:KnownProxies`, e.g. `Proxy__KnownProxies__0=172.17.0.1` for a proxy in Docker. With a proxy anywhere else and that setting missing, all clients share the proxy's IP and its per-IP budget.

# Configuration

ytp reads its settings from these sources, in order. A later source overrides an earlier one:

1. `appsettings.json` next to the binary. Releases ship it, so unpacking a new release overwrites it. Don't edit it on a server.
2. `appsettings.<Environment>.json` next to the binary. The environment is `Production` unless `ASPNETCORE_ENVIRONMENT` says otherwise, so on a server this is `appsettings.Production.json`. Releases don't ship it, so it survives upgrades. Put plain settings here.
3. Environment variables. Put secrets here: API keys, the signing key and bucket credentials.

The setting names are listed in the [README](../README.md).

## Names in JSON and in the environment

A setting's path in JSON becomes an environment variable name with `__` (two underscores) between the sections. Array items are numbered.

| JSON | Environment variable |
|---|---|
| `{ "Cache": { "MaxBytes": 9663676416 } }` | `Cache__MaxBytes=9663676416` |
| `{ "Cache": { "S3": { "Bucket": "power-cast" } } }` | `Cache__S3__Bucket=power-cast` |
| `{ "Auth": { "Keys": [ "<key1>", "<key2>" ] } }` | `Auth__Keys__0=<key1>`, `Auth__Keys__1=<key2>` |

Example `appsettings.Production.json`:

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

## How environment variables reach ytp

Environment variables are not global. A process gets them from whatever starts it, and a change affects only processes started after it. A file of `KEY=VALUE` lines does nothing until something reads it.

| How | Who sees the variables | Use it for |
|---|---|---|
| systemd `EnvironmentFile=` | only the ytp service | servers, see [Server setup](server.md) |
| `set -a; . file; set +a` in a subshell | that subshell and ytp | local runs, see below |
| `VAR=value ./ytp` | that one command | quick tests |
| `export VAR=value` | that shell and everything started from it | debugging |
| `~/.bashrc`, `~/.zshrc`, `/etc/environment` | every shell or login | not for secrets: every program you run can read them |

ytp reads its variables only when it starts. After changing them, restart it.

### Env file format

One `KEY=VALUE` per line, with `#` for comments. Use no `export` and no spaces around `=`. systemd doesn't expand `$`. A file in this format works both for systemd and with `set -a; . file`, as long as values contain no spaces or shell characters. Quote such values: `KEY='value'`.

Generate keys (32+ characters) with:

```bash
openssl rand -base64 32
```

Keep an env file readable only by its owner:

```bash
chmod 600 <file>
```

### Running locally with an env file

Keep local secrets in a file outside the repository, e.g. `~/.config/ytp/r2.env`:

```bash
mkdir -p ~/.config/ytp && install -m 600 /dev/null ~/.config/ytp/r2.env
```

Load it only for the run. The parentheses start a subshell, so the variables are gone from your terminal when ytp exits:

```bash
(set -a; . ~/.config/ytp/r2.env; set +a; Kestrel__Endpoints__Http__Url=http://127.0.0.1:5497 dotnet run --project ytp)
```

- `set -a` exports every variable the file defines, so the child process (ytp) inherits them.
- `dotnet run` uses the `Development` environment, so the fixed, non-secret API keys in `appsettings.Development.json` work.
- Port 497 is below 1024, and only root may listen on it by default. `Kestrel__Endpoints__Http__Url` replaces the built-in `*:497` with another port.

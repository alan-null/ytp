# Publishing and releases

## Publish

```bash
scripts/publish linux-x64 1.0.0
```

Arguments are optional: `scripts/publish [RID] [VERSION]` (defaults: `linux-x64`, `0.0.0-local`). The script runs a self-contained, single-file `dotnet publish` into `artifacts/<RID>/`:

- `ytp`: the executable
- `appsettings.json`: optional configuration (logging); it is read from the binary's directory

Development-only files (`appsettings.Development.json`, `web.config`, static web asset manifests) are removed from the output. CI uses the same script.

To package binaries the same way a release does:

```bash
scripts/package 1.0.0 linux-x64 linux-arm64
```

This writes `dist/ytp-<RID>.tar.gz` (`ytp`, `appsettings.json`, `VERSION`) and `dist/SHA256SUMS`.

## CI and releases (GitHub Actions)

| Workflow | Trigger | What it does |
|---|---|---|
| `ci.yml` | pull request, push to `master`, manual | Restore and build. On `master` pushes, also publishes a `linux-x64` snapshot as a workflow artifact (kept 14 days). |
| `release.yml` | push of a `v*.*.*` tag | Runs `ci.yml`, publishes `linux-x64` and `linux-arm64`, packages them, and creates a GitHub Release with generated notes. |

## Cutting a release

From an up-to-date `master` with green CI:

```bash
git tag v1.0.0
```

```bash
git push origin v1.0.0
```

- The version is taken from the tag without the `v` (`v1.0.0` → `1.0.0`) and stamped into the binary and the `VERSION` file.
- A tag with a suffix, e.g. `v1.1.0-rc.1`, is published as a **pre-release** and never becomes "latest".
- If the release job fails, fix the problem, delete the tag (`git push --delete origin v1.0.0`, `git tag -d v1.0.0`) and tag again.

Release assets (names are stable across versions):

- `ytp-linux-x64.tar.gz`
- `ytp-linux-arm64.tar.gz`
- `SHA256SUMS`

To install a release on a server, see [Server setup](server.md).

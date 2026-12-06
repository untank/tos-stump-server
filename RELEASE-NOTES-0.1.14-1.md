# Stump 0.1.14-1 for TOS 7

TOS 7 Docker application package (four files) for [Stump](https://github.com/stumpapp/stump),
an open-source comics, manga and digital book server with OPDS and a web reader.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `stump-server_x86_64.tar.gz` | `427eb1abe18a759ff98f708c62711d2b5c616c44824c69b3a206ed546e109152` |
| aarch64 | `stump-server_aarch64.tar.gz` | `f6dd7cbf6a38b3197a442daa3fc2284311ce3247b77b2d3c8b834063ac8dd976` |

## Details

- Upstream image: `aaronleopold/stump:0.1.14` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `stump-server`; `depend`: `["DockerEngine"]`
- Web UI: host `18093` → container `10801`
- Container user: `1000:1000` (non-root)
- Config/SQLite: `/Volume1/DockerAppData/stump-server/config`
- Media library: `/Volume1/DockerAppData/stump-server/data`
- Features: library scanning, series/volume metadata, OPDS, web reader, reading
  progress, collections, search, users and permissions.

## Non-root implementation

The upstream entrypoint starts as root, creates a `stump` user, chowns the
directories and drops privileges with `su`. This package bypasses that
entrypoint and runs `/app/stump` directly as UID 1000. The config and media
library directories must be writable by `1000:1000`.

## First start

```bash
sudo mkdir -p /Volume1/DockerAppData/stump-server/config \
              /Volume1/DockerAppData/stump-server/data
sudo chown -R 1000:1000 /Volume1/DockerAppData/stump-server
```

Put comics/e-books in the media library (or symlink an existing folder there).
The first visit completes setup and creates the administrator account.

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the package above: cold start and restart both healthy, web
  UI HTTP 200, process running as UID 1000, and the config/SQLite files
  persisted across restart. The SQLite file is actively written at startup, so
  its byte hash is not stable; persistence was checked by file existence and
  successful restart.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream Stump is licensed under **MIT**. Source:
<https://github.com/stumpapp/stump>. This package distributes only the TOS
integration files and does not modify the upstream application.

# Stump for TOS 7 · Docker application

TOS 7 Docker application package for [Stump](https://github.com/stumpapp/stump)
(package version `0.1.14-1`). App Center installs it through DockerEngine and
runs the upstream `aaronleopold/stump:0.1.14` image.

Stump is an open-source comics, manga and digital book server with OPDS and a
web reader. It scans a media library, recognizes series and volumes, manages
metadata and covers, tracks reading progress, and provides collections, search,
users and permissions, book-club discussions and a mobile-friendly reader.

## Package

```text
stump-server_<arch>.tar.gz
├── config.ini
├── stump-server.lang
├── stump-server.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `stump-server`
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `18093`, protocol `http`
- Web: host `18093` → container `10801`
- Config/SQLite: `/Volume1/DockerAppData/stump-server/config` → `/config`
- Media library: `/Volume1/DockerAppData/stump-server/data` → `/data`
- Container user: `1000:1000` (non-root)

## Non-root implementation

The upstream entrypoint starts as root, creates a `stump` user, chowns
`/config`, `/data` and `/app`, then drops privileges with `su`. This package
bypasses that entrypoint and runs `/app/stump` directly as UID/GID `1000:1000`.
The config and media library directories must be writable by `1000:1000`.

## First start

```bash
sudo mkdir -p /Volume1/DockerAppData/stump-server/config \
              /Volume1/DockerAppData/stump-server/data
sudo chown -R 1000:1000 /Volume1/DockerAppData/stump-server
```

Put comics/e-books in `/Volume1/DockerAppData/stump-server/data`, or symlink an
existing folder there. Open `http://<NAS>:18093`; the first visit completes the
setup and creates the administrator account.

## Build

```bash
./build.sh x86_64
./build.sh aarch64
```

## Install

Docker applications are installed by App Center from the online package; the
local `/app/install/manual` path does not support Docker applications. For
local functional validation, extract the package and run `docker compose up -d`.

## Validation

- x86_64: validated on TOS 7.1.0498-beta / App Center 1.1.0012 with the final
  package SHA-256; cold start and restart both healthy, web UI returns HTTP 200,
  the process runs as UID 1000, and the config/SQLite files persist across
  restart.
- aarch64: build and static validation only; no ARM hardware was available.

## Notes

- The upstream Docker documentation uses `aaronleopold/stump`; this is the
  project's official Docker Hub image (author namespace).
- The UI is plain HTTP. Put it behind a TLS-terminating reverse proxy before
  exposing it to the internet.
- Back up the `config` directory (SQLite database, settings) and the media
  library.

## License

Upstream Stump is licensed under **MIT**. Source:
<https://github.com/stumpapp/stump>. This package distributes only the TOS
integration files and does not modify the upstream application.

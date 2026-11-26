# HOTOSM Development Environment

Unified development environment for HOTOSM applications using subdomain routing that mirrors production architecture.

## Overview

This repo orchestrates multiple HOTOSM applications:
- **Portal** - Main application portal
- **Login** - Authentication & SSO service (includes auth-libs)
- **Drone-TM** - Drone Tasking Manager
- **Tasking Manager** - Collaborative mapping task manager
- **fAIr** - AI-assisted mapping tool
- **ChatMap** - AI-powered map data extraction from chat
- **OpenAerialMap** - Open imagery catalogue (frontend + STAC API)

All services run locally with subdomain routing (just like production):
```
https://portal.hotosm.test        → Portal
https://dronetm.hotosm.test       → Drone-TM
https://tm.hotosm.test            → Tasking Manager
https://fair.hotosm.test          → fAIr
https://chatmap.hotosm.test       → ChatMap
https://openaerialmap.hotosm.test → OpenAerialMap
https://oam-upload.hotosm.test    → OpenAerialMap Uploader
https://oam-browser.hotosm.test   → OpenAerialMap STAC Browser
https://login.hotosm.test         → Hanko SSO
https://minio.hotosm.test         → MinIO Console
https://traefik.hotosm.test       → Traefik Dashboard
```

## Quick Start

### Prerequisites

**All Platforms:**
- [Docker Desktop](https://docs.docker.com/get-docker/) (Windows, macOS, Linux)
- [pnpm](https://pnpm.io/installation) for JavaScript dependencies
- [uv](https://docs.astral.sh/uv/) for Python dependencies
- [Git Bash](https://git-scm.com/downloads) (Windows only)

**macOS Specific:**
- Bash 4+ required (macOS ships with 3.2)
  ```bash
  brew install bash
  ```
  No need to change your default shell - just ensure Homebrew's bin is in your PATH

### 1. Create HOT folder and clone

First, create a folder where all HOTOSM repos will live (hot-dev-env + sibling repos):

```bash
# Linux/macOS
mkdir -p ~/dev/HOT && cd ~/dev/HOT

# Windows (Git Bash)
mkdir -p /c/dev/HOT && cd /c/dev/HOT
```

Then clone hot-dev-env inside it:

```bash
git clone https://github.com/LawalCoop/hot-dev-env.git
cd hot-dev-env
```

### 2. Run Setup

```bash
# This will:
# - Check for/clone missing repos (portal, login, drone-tm, fAIr, chatmap)
# - Switch portal and login to develop branch automatically
# - Create .env files from examples
# - Configure hosts file for *.hotosm.test domains
make setup
```

The setup script will guide you through:
1. **Cloning missing repositories** (if needed)
2. **Switching to develop branch** for portal and login
3. **Creating .env files** from .env.example templates
4. **Configuring hosts file** with instructions for your OS

Your final directory structure:
```
<parent-directory>/
├── hot-dev-env/
├── portal/          (on develop branch)
├── login/           (on develop branch, includes auth-libs/)
├── drone-tm/
├── fAIr/
└── chatmap/
```

### 3. Setup HTTPS (Recommended)

```bash
make setup-https
```

This installs mkcert and generates SSL certificates. Required for:
- WebAuthn/Passkeys (Hanko authentication)
- Service Workers and modern web features
- Testing production-like HTTPS environment

**Supports:**
- **macOS**: Auto-install via Homebrew
- **Linux**: Auto-install via wget
- **Windows**: Choose Chocolatey, Scoop, or manual installation

### 4. Install Dependencies

```bash
make install
```

This will:
- Build and distribute auth-libs
- Install Portal frontend and backend deps
- Install Login frontend and backend deps
- Install Drone-TM frontend and backend deps

### 5. Start Everything

```bash
make dev
```

Open in your browser:
- **Portal:** https://portal.hotosm.test
- **Drone-TM:** https://dronetm.hotosm.test
- **Tasking Manager:** https://tm.hotosm.test
- **fAIr:** https://fair.hotosm.test
- **ChatMap:** https://chatmap.hotosm.test
- **Login:** https://login.hotosm.test
- **MinIO Console:** https://minio.hotosm.test (admin/password)
- **Traefik Dashboard:** https://traefik.hotosm.test

Press `Ctrl+C` to stop all services.

## Platform-Specific Notes

### Windows
- Use **Git Bash** to run all make commands
- The setup script will guide you to edit `C:\Windows\System32\drivers\etc\hosts` manually
- For mkcert, choose Chocolatey (recommended) or Scoop during `make setup-https`

### macOS
- Requires **Bash 4+** (see Prerequisites section)
- mkcert installs automatically via Homebrew
- hosts entries added via `sudo` command provided by setup script
- **Keep the repos out of iCloud Drive.** Syncing deletes and resurrects
  files, which breaks git checkouts and Docker bind mounts. Use a plain folder
  such as `~/Projects/HOT`.
- **Docker disk space.** `make dev` builds and runs ~40 containers, each with
  its own database. Check Docker Desktop → Settings → Resources → Advanced →
  *Virtual disk limit* and `docker system df`; `docker builder prune` frees the
  build cache. Raise the limit only while macOS itself has room to spare.
- **Apple Silicon.** Images without an ARM64 build run under emulation
  (`platform: linux/amd64` in the compose files), so they start more slowly.
- **Prefer per-app targets** (`make dev-oam`, `make dev-portal`, …).
  Docker Desktop cannot mount a file inside an already mounted folder, which
  stops `make dev` at Export Tool; see Troubleshooting.
- **curl does not trust mkcert.** Browsers read the macOS Keychain; curl does
  not. Use `curl --cacert "$(mkcert -CAROOT)/rootCA.pem" https://…`
  (`make health` already does).

### Linux
- All automated - just run `make setup`
- mkcert downloads and installs automatically
- hosts entries added via `sudo` command provided by setup script

## Common Commands

```bash
# Development
make dev              # Start all services
make dev-portal       # Start Portal only
make dev-login        # Start Login only
make dev-dronetm      # Start Drone-TM only
make dev-fair         # Start fAIr only
make dev-chatmap      # Start ChatMap only
make stop             # Stop all services
make restart          # Restart all services

# Logs
make logs             # Show all logs
make logs-follow      # Follow all logs (live)

# Management
make ps               # Show running services
make health           # Check service health
make auth-libs        # Update auth-libs (in login/auth-libs/)
make update           # Git pull all repos

# Cleanup
make clean            # Stop and remove all containers/volumes
```

## Architecture

### Subdomain Routing with Traefik

All services are accessed via subdomains:

```
┌──────────────────────────────────────────────┐
│  Browser: https://portal.hotosm.test        │
└───────────────┬──────────────────────────────┘
                │
       ┌────────▼────────┐
       │    Traefik      │  (Port 443 HTTPS)
       │  Reverse Proxy  │  (Port 80 → 443 redirect)
       └────────┬────────┘
                │
        ┌───────┴───────┬──────────┬──────────┬──────────┐
        │               │          │          │          │
   ┌────▼────┐    ┌────▼────┐ ┌──▼───┐  ┌───▼───┐ ┌────▼────┐
   │ Portal  │    │Drone-TM │ │Login │  │ Hanko │ │  MinIO  │
   │ :5173   │    │  :3040  │ │:5174 │  │ :8000 │ │  :9090  │
   └─────────┘    └─────────┘ └──────┘  └───────┘ └─────────┘
                                           │ SSO
                                   ┌───────┴────────┐
                                   │  Hanko DB      │
                                   │  PostgreSQL    │
                                   └────────────────┘
```

This mirrors production architecture where:
- `portal.hotosm.org` → Portal
- `dronetm.hotosm.org` → Drone-TM
- `login.hotosm.org` → Hanko SSO

### Repository Structure

```
HOT/
├── hot-dev-env/          # This repo (orchestration only)
│   ├── docker-compose.yml
│   ├── Makefile
│   ├── scripts/
│   └── traefik/
│
├── portal/               # Portal repo (independent)
├── login/                # Login/SSO repo (includes auth-libs/)
│   └── auth-libs/        # Shared authentication libraries
├── drone-tm/             # Drone-TM repo (independent)
├── fAIr/                 # fAIr repo (independent)
└── chatmap/              # ChatMap repo (independent)
```

Each app repo maintains its own:
- Git history
- CI/CD pipelines
- `.env` files
- Dependencies

The `hot-dev-env` repo only contains orchestration config (docker-compose, Makefile, scripts).

### Services

| Service | URL | Port | Description |
|---------|-----|------|-------------|
| Portal Frontend | https://portal.hotosm.test | 5173 | React app (Vite) |
| Portal Backend | https://portal.hotosm.test/api | 8000 | FastAPI |
| Drone-TM Frontend | https://dronetm.hotosm.test | 3040 | React app (Vite) |
| Drone-TM Backend | https://dronetm.hotosm.test/api | 8000 | FastAPI |
| Tasking Manager Frontend | https://tm.hotosm.test | 3000 | React app (Craco) |
| Tasking Manager Backend | https://tm.hotosm.test/api | 5000 | FastAPI |
| fAIr Frontend | https://fair.hotosm.test | 3000 | React app (Vite) |
| fAIr Backend | https://fair.hotosm.test/api | 8000 | Django |
| ChatMap Frontend | https://chatmap.hotosm.test | 5173 | React app (Vite) |
| Login Frontend | https://login.hotosm.test/app | 5174 | React app (Vite) |
| Login Backend | https://login.hotosm.test/api | 8000 | FastAPI |
| Hanko Auth | https://login.hotosm.test | 8000 | Hanko SSO (internal) |
| MinIO Console | https://minio.hotosm.test | 9090 | S3 storage UI |
| Traefik Dashboard | https://traefik.hotosm.test | 8080 | Routing config |

### Shared Services

- **Hanko** - Centralized SSO authentication
- **PostgreSQL** - Separate databases for Portal, Drone-TM, and Hanko
- **Redis** - Cache and task queue for Drone-TM
- **MinIO** - S3-compatible storage for drone imagery
- **NodeODM** - Imagery processing

## Development Workflow

### Working on Portal

```bash
# Start only Portal services
make dev-portal

# In another terminal, you can also run Portal locally
cd ../portal
make dev-frontend  # Frontend on :5173
make dev-backend   # Backend on :8000
```

#### Using the local hotosm-permissions library

Until it's published, portal-backend can load `../login/permissions-libs/python/src` from source (via `docker-compose.permissions-libs.yml`). `make dev-portal-permissions` starts Portal + Login with it; `make link-permissions-libs` recreates portal-backend and portal-frontend with it (uvicorn reloads on save); `make unlink-permissions-libs` goes back to plain `docker-compose.yml`.

The same override mounts the `@hotosm/permissions` web component (`../login/permissions-libs/web-component`) into portal-frontend. Build it on the host first (`pnpm build`, or `pnpm watch`, in that folder); Vite only picks up the alias at startup, so recreate portal-frontend (`make link-permissions-libs`) after the first build.

### Working on Login

The Login service works in two modes:

**Mode 1: Hanko Only (default)**
- When `login/frontend/` and `login/backend/` don't exist
- Only Hanko authentication service runs
- Used initially, before custom login page is created

**Mode 2: Custom Login (when migrated)**
- When `login/frontend/` and `login/backend/` exist
- Custom React login page + FastAPI backend
- Hanko runs as backend service for JWT validation

```bash
# Start only Login services (requires frontend/backend)
make dev-login

# Or run locally
cd ../login
cd frontend && pnpm dev  # Frontend on :5174
cd backend && uv run uvicorn app.main:app --reload  # Backend on :8000
```

### Working on Drone-TM

```bash
# Start only Drone-TM services
make dev-dronetm

# Or run locally
cd ../drone-tm
pnpm --filter frontend dev  # Frontend on :3040
cd src/backend && uv run uvicorn app.main:app --reload  # Backend on :8000
```

### Working on Tasking Manager

```bash
# Starts TM plus Hanko and Login (needed for SSO)
make dev-tm
```

TM needs its own OSM OAuth2 app (scopes `read_prefs write_api`). Register it on the
OSM dev server so iD/Rapid saves don't touch the real map:
https://master.apis.dev.openstreetmap.org/oauth2/applications/new

Redirect URIs:
- `https://tm.hotosm.test/authorized`
- `https://tm.hotosm.test/api/v2/system/authentication/osm/callback/`

Then set in `.env`:

```bash
TM_CLIENT_ID=...
TM_CLIENT_SECRET=...
TM_OSM_SERVER_URL=https://master.apis.dev.openstreetmap.org
TM_OSM_SERVER_API_URL=https://master.apis.dev.openstreetmap.org
```

The frontend takes a few minutes to compile the first time (it builds iD and Rapid).

### Working on fAIr

```bash
# Start only fAIr services
make dev-fair

# Or run locally
cd ../fAIr
cd frontend && pnpm dev  # Frontend on :3000
cd backend && python manage.py runserver  # Backend on :8000
```

**Note:** fAIr uses an auto-install entrypoint. When `package.json` changes, just restart the container and dependencies will be reinstalled automatically:
```bash
docker compose restart fair-frontend
```

### Working on OpenAerialMap

```bash
# Frontend, STAC API, uploader, Login UI, Hanko and Mailhog
make dev-oam
```

- Frontend: <https://openaerialmap.hotosm.test> (Vite with hot reload, mounted
  from `../openaerialmap/frontend`)
- STAC API: <https://openaerialmap.hotosm.test/api>
- Uploader: <https://oam-upload.hotosm.test>, signed in with the local Hanko
  (`AUTH_PROVIDER=hotosm`). `app/` is mounted from
  `../openaerialmap/backend/uploader-api` and reloads on change. Uploads go to
  `oam-rustfs` (<https://oam-s3.hotosm.test>) and stay unprocessed; to process
  them, see [Processing OAM uploads](#processing-oam-uploads).
- STAC Browser: <https://oam-browser.hotosm.test>, the uploader's "View" link
  for a processed upload. Its "Open in iD", "Open in JOSM" and tile links need
  TiTiler, which hot-dev-env does not run, so they do not work locally.
- `VITE_HANKO_URL` points the header's sign-in at the local Hanko. "Log in"
  opens <https://login.hotosm.test/app>, so `login-frontend` and `login-backend`
  must be running; `make dev-oam` starts them.
- To create an account, read the verification code at <https://mail.hotosm.test>.
- Map tiles, footprints and imagery come from production, since the local
  catalogue starts empty.

#### Processing OAM uploads

`make dev-oam` stores uploads but does not process them. In production each
upload is turned into a catalogue item by a pipeline of five steps (fetch,
validate, convert, metadata, register) that runs on Kubernetes with Argo
Workflows. `make dev-oam-pipeline` runs that same pipeline locally, so you can
test the whole flow: sign in, upload, wait for "Succeeded", and find the item
at <https://openaerialmap.hotosm.test/api>.

The Kubernetes cluster is the one OAM uses for its own tests (Talos Linux in
Docker, with Argo), created by OAM's `just k8s` recipe. hot-dev-env only
connects the uploader to it.

**Requirements**

- [`just`](https://github.com/casey/just) (`brew install just`). OAM's recipe
  installs `kubectl` if missing; `talosctl` is installed by hot-dev-env (see
  below).
- `../openaerialmap` checked out next to this repo.
- About 8 GB of memory for Docker on top of what you already run: the cluster
  takes about 7 GB, and each pipeline step up to 3 GB.
- Ports 9000 (rustfs) and 8091 (uploader) free on the host. Workflow pods
  reach those two services through them.

**Steps**

1. Start OAM with processing. The first run creates the cluster and takes a
   few minutes; later runs reuse it.

   ```bash
   make dev-oam-pipeline
   ```

2. Optional: build the pipeline images from your `../openaerialmap` checkout,
   so workflows run your local changes. Without this the cluster uses the
   images published from OAM's `main`. Run it again after changing pipeline
   code.

   ```bash
   make oam-pipeline-images
   ```

3. Open <https://oam-upload.hotosm.test>, sign in and upload a GeoTIFF. Use
   real imagery or a smooth synthetic image: the convert step rejects random
   noise, because it cannot compress it within its quality limit.

4. Follow the upload in "Your uploads" (Queued → Processing → Succeeded), or
   in the cluster:

   ```bash
   kubectl -n argo get workflows
   ```

5. Open the item with "View" in "Your uploads" (STAC Browser), or check it in
   the local catalogue:

   ```bash
   curl -s https://openaerialmap.hotosm.test/api/collections/openaerialmap/items/<upload id> | jq .properties
   ```

When you are done, free the cluster's memory. Uploads then stay unprocessed
until the next `make dev-oam-pipeline`.

```bash
make oam-cluster-destroy
```

**How it is wired**

- `scripts/oam-cluster.sh` (`make oam-cluster`) creates or reuses the cluster
  with `just test cluster-available` in `../openaerialmap`, which also loads
  OAM's WorkflowTemplate. It then adds the two Secrets the template needs and
  writes `.oam-kubeconfig` for the uploader.
- `docker-compose.oam-pipeline.yml` turns on Argo in `oam-uploader-api`,
  mounts `.oam-kubeconfig`, and publishes rustfs and the uploader on the host.
  Workflow pods cannot resolve compose service names; they reach both through
  the Talos network gateway, `10.5.0.1`, as in OAM's `just test dev-cluster`.
- `make dev-oam` (without `-pipeline`) puts the uploader back to storing
  uploads only.

**Troubleshooting**

- *The cluster never gets past "waiting for Talos API".* Talos 1.14 does not
  boot inside Docker Desktop ("failed to set up /etc overlay"). The script
  installs talosctl v1.13.11 in `.bin/` and runs OAM's recipe with it; if a
  cluster was already created with 1.14, remove it with
  `make oam-cluster-destroy` and start again.
- *kubectl times out on `10.5.0.2:6443` (macOS).* Docker Desktop does not
  route container IPs to the host. The script points kubectl at the port
  Docker publishes instead; run `make oam-cluster` again to fix it.
- *An upload stays "Queued for processing".* Look at the cluster's events:

  ```bash
  kubectl -n argo get events --sort-by=.lastTimestamp | tail
  ```

  `secret "argo-odm.service-account-token" not found` means the cluster was
  set up without the script; run `make oam-cluster`.
- *A step fails.* Read its logs:

  ```bash
  kubectl -n argo logs -l workflows.argoproj.io/workflow=<workflow name> -c main
  ```

### Updating Auth-libs

Auth-libs lives inside the login repo at `login/auth-libs/`. When you make changes:

```bash
# 1. Edit source in ../login/auth-libs/

# 2. Build and distribute
make auth-libs

# 3. Restart services to pick up changes
make restart
```

## Configuration

### Environment Variables

Main `.env` file (this repo):
```bash
COOKIE_SECRET=...           # Shared session secret
OSM_CLIENT_ID=...          # OSM OAuth
OSM_CLIENT_SECRET=...      # OSM OAuth
```

Also configure individual app `.env` files:
- `../portal/.env`
- `../drone-tm/.env`

### OSM OAuth Setup

1. Register OAuth app at: https://www.openstreetmap.org/oauth2/applications/new
2. Set redirect URI: `https://login.hotosm.test/thirdparty/callback/openstreetmap`
3. Add Client ID and Secret to `../login/hanko-config.yaml`

### Hosts File Configuration

The setup script will detect your OS and provide instructions to add:

```
127.0.0.1 portal.hotosm.test
127.0.0.1 dronetm.hotosm.test
127.0.0.1 tm.hotosm.test
127.0.0.1 fair.hotosm.test
127.0.0.1 chatmap.hotosm.test
127.0.0.1 login.hotosm.test
127.0.0.1 minio.hotosm.test
127.0.0.1 traefik.hotosm.test
```

**File locations:**
- Linux/macOS: `/etc/hosts`
- Windows: `C:\Windows\System32\drivers\etc\hosts`

**Why?** The `.hotosm.test` domains match production (`hotosm.org`) for consistent development experience.

## Troubleshooting

### Services won't start

```bash
# Check Docker is running
docker ps

# Check ports aren't already in use
lsof -i :80
lsof -i :5432

# Clean and restart
make clean
make dev
```

### Can't access *.hotosm.test URLs

1. **Verify hosts file entries:**
   - Linux/macOS: `cat /etc/hosts | grep hotosm.test`
   - Windows: `type C:\Windows\System32\drivers\etc\hosts | findstr hotosm.test`

2. **Test DNS resolution:**
   ```bash
   ping portal.hotosm.test
   # Should reply from 127.0.0.1
   ```

3. **Clear DNS cache:**
   - Linux: `sudo systemd-resolve --flush-caches`
   - macOS: `sudo dscacheutil -flushcache`
   - Windows: `ipconfig /flushdns`

4. **Check Traefik is running:**
   ```bash
   docker ps | grep traefik
   # View dashboard: https://traefik.hotosm.test
   ```

### Browser rejects the certificate

If the certificate is `TRAEFIK DEFAULT CERT`, Traefik is not reading
`traefik-tls.yml`. Usually that path is an empty directory Docker created
when the file was missing:

```bash
ls -ld traefik-tls.yml          # a directory instead of a file?
rmdir traefik-tls.yml && git checkout -- traefik-tls.yml
docker compose up -d --force-recreate traefik
```

See [docs/HTTPS_SETUP.md](docs/HTTPS_SETUP.md) for the rest.

### Databases fail with "No space left on device"

Docker's virtual disk is full, not your machine's:

```bash
docker system df        # what is using the space
docker builder prune    # build cache, rebuilt on demand
```

Avoid `docker system prune --volumes`: it deletes every project's databases.
On macOS, see the Docker disk notes under Platform-Specific Notes.

### `make dev` stops with a mount error (macOS)

`make dev` aborts with `make mountpoint ... file exists` or `mountpoint ...
is outside of rootfs` for `export-tool-app`. Docker Desktop cannot bind a
file into a folder that is itself a bind mount. Containers started before the
error keep running; start the app you need with its own target
(`make dev-oam`, `make dev-portal`, …), or `docker compose up -d <service>`.

### Portal can't connect to Drone-TM

- Check both services are running: `make ps`
- Check Traefik routing: http://traefik.localhost
- Check Docker network: `docker network inspect hotosm-dev`

### Hot reload not working

- Ensure volumes are mounted correctly in docker-compose.yml
- Restart the specific service: `docker compose restart portal-frontend`
- Check file permissions on host

### Database connection errors

```bash
# Check databases are running
make ps

# View logs
make logs-follow | grep postgres

# Reset databases
make clean
make dev
```

## Contributing

When making changes:

1. Each app stays in its own repo
2. Only orchestration config lives in `hot-dev-env`
3. Commit changes in the appropriate repo
4. Test with `make dev` before pushing

## License

Same as individual projects (typically AGPL-3.0 for HOTOSM projects).

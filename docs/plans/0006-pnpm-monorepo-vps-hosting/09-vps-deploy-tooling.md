# 09: VPS deploy tooling and workflow

**Epic:** [0006 pnpm monorepo and self-hosted UI](README.md)
**Owner:** Claude
**Status:** Todo
**Depends on:** 07, 08
**Size:** L — new deploy script with argument validation and automatic rollback, compose + nginx configs, and a CI workflow, none of which can be tested against the real VPS until story 13

## User story

As the maintainer, I want production and develop deployed to the VPS by CI, through a deploy script that can only do safe things, so that releases go live without me logging in and I can roll back with one command.

## Description

Everything lives in `deploy/vps/` and `.github/workflows/`. The human installs it in story 13.

**`deploy/vps/compose.yaml`** (compose project `orfarchiv-ui`, installed as `/opt/orfarchiv-ui/compose.yaml`):

```yaml
name: orfarchiv-ui
x-ui: &ui
  restart: unless-stopped
  read_only: true
  tmpfs: [/tmp]
  environment: &ui-env
    PORT: "8080"
    ADDRESS_HEADER: X-Real-IP
    PROTOCOL_HEADER: X-Forwarded-Proto
    HOST_HEADER: X-Forwarded-Host
  healthcheck:
    test: ["CMD", "wget", "-q", "-O", "/dev/null", "http://127.0.0.1:8080/"]
    interval: 10s
    timeout: 5s
    retries: 3
    start_period: 20s
  networks: [orfarchiv]
  logging: { driver: json-file, options: { max-size: 10m, max-file: "3" } }
services:
  ui-prod:
    <<: *ui
    image: ghcr.io/robin-w151/orfarchiv-ui:${UI_PROD_TAG:?}
    env_file: [env/prod.env]
    volumes: [./secrets/prod:/run/secrets:ro]
    ports: ["127.0.0.1:8180:8080"]
  ui-develop:
    <<: *ui
    image: ghcr.io/robin-w151/orfarchiv-ui:${UI_DEVELOP_TAG:?}
    env_file: [env/develop.env]
    volumes: [./secrets/develop:/run/secrets:ro]
    ports: ["127.0.0.1:8181:8080"]
networks:
  orfarchiv:
    external: true
    name: ${ORFARCHIV_NETWORK:?}   # the existing <project>_orfarchiv-db-network
```

The tags live in `/opt/orfarchiv-ui/.env` (`UI_PROD_TAG`, `UI_DEVELOP_TAG`, `ORFARCHIV_NETWORK`), which only the deploy script writes.

**`deploy/vps/env/{prod,develop,preview}.env.example`**: every server env var from `ui/src/env.ts` with comments. Secrets are given as `*_FILE=/run/secrets/<name>` (supported by `ui/entrypoint.sh` for `ORFARCHIV_DB_URL(S)` and `ORFARCHIV_EMBEDDING_TOKEN`). `ORFARCHIV_DB_URLS` example: first the VPS MongoDB over the internal network (`mongodb://<user>:<pw>@orfarchiv-db:27017/?directConnection=true&authSource=admin`), then M0. `ORFARCHIV_EMBEDDING_URL` uses the embedding service name on the same network (TODO: confirm the service name in story 13).

**`deploy/vps/orfarchiv-deploy`** (bash, `set -euo pipefail`, installed as `/usr/local/bin/orfarchiv-deploy`, used as an SSH forced command, so it reads `$SSH_ORIGINAL_COMMAND` when set and `"$@"` otherwise):

- `deploy <prod|develop> <tag>`: validate `tag` against `^[0-9A-Za-z][0-9A-Za-z._-]{0,63}$`, `docker pull`, remember the old tag, write the new one into `.env`, `docker compose up -d --no-deps ui-<env>`, and wait up to 90 s for `healthy`. If it isn't healthy, write the old tag back, recreate the container, print the last 50 log lines and exit 1. On success, print `deployed ui-<env> <old> -> <new>` and `docker image prune` dangling ui images.
- `rollback <prod|develop>`: redeploy the previous tag (kept in `.env.previous`).
- `status`: tags, health and uptime of all ui containers (previews included, story 10).
- Any other input: print usage, exit 2. Never pass user input to a shell unquoted.
- Uses a lock (`flock /opt/orfarchiv-ui/.lock`) so parallel deploys queue.
- Configurable via `/etc/orfarchiv-deploy.conf` (base dir, ports, limits), with defaults in the script.

**`deploy/vps/nginx/`** (installed under `/etc/nginx/`):

- `conf.d/orfarchiv-ui-cache.conf`: `proxy_cache_path /var/cache/nginx/orfarchiv-ui levels=1:2 keys_zone=orfarchiv_ui:20m max_size=1g inactive=1h use_temp_path=off;` and `limit_req_zone $binary_remote_addr zone=orfarchiv_api:10m rate=20r/s;`.
- `sites-available/orfarchiv.news`: port 80 → 301 to https. On 443 (`http2 on`): `server_name orfarchiv.news` (+ `www` with a 301 to the apex if confirmed), certs from story 11, `add_header Strict-Transport-Security "max-age=63072000" always`. `location /` proxies to `127.0.0.1:8180` with `proxy_http_version 1.1`, `Host $host`, `X-Real-IP $remote_addr`, `X-Forwarded-For`, `X-Forwarded-Proto $scheme`, `X-Forwarded-Host $host`. `location /api/trpc/` adds `proxy_cache orfarchiv_ui`, `proxy_cache_methods GET HEAD`, `proxy_cache_key $scheme$host$request_uri`, `proxy_cache_lock on`, `add_header X-Cache-Status $upstream_cache_status always`, and `limit_req zone=orfarchiv_api burst=40 nodelay`. Verify that nginx caches for `s-maxage` even with `max-age=0`. If it doesn't, have the app send `X-Accel-Expires` alongside the existing `Cache-Control` in `router.ts`, and keep `max-age=0` for browsers.
- `sites-available/develop.orfarchiv.news`: same, pointing to `127.0.0.1:8181`, plus `add_header X-Robots-Tag "noindex, nofollow" always`.

**`.github/workflows/deploy.yaml`** (reusable: `workflow_call` + `workflow_dispatch`, inputs `environment` (`production|develop`) and `tag`):

- job `deploy`: `if: vars.DEPLOY_ENABLED == 'true'`, GitHub `environment: production|develop` with `url: https://orfarchiv.news` / `https://develop.orfarchiv.news` (this creates GitHub deployments). It writes `secrets.VPS_DEPLOY_SSH_KEY` and `secrets.VPS_DEPLOY_KNOWN_HOSTS` to `~/.ssh`, then runs `ssh orfarchiv-deploy@${{ secrets.VPS_DEPLOY_HOST }} deploy <prod|develop> <tag>`.
- job `e2e` (needs `deploy`): Playwright Chromium against the env URL with `TEST_BASE_URL`, report as an artifact (same as today's `test.yaml`). No cache-busting headers, because the tests should see what real users see.
- Callers:
  - `release.yaml` (story 07): after the ui image job on `main`, call `deploy.yaml` with `production` and the released version.
  - new `develop.yaml`: on `push` to `develop` with paths `ui/**`, `shared/**`, `pnpm-lock.yaml`, build `ghcr.io/robin-w151/orfarchiv-ui:develop-<shortsha>` (amd64 only, `PUBLIC_APP_MODE=dev`), then call `deploy.yaml` with `develop`. This is independent of releases, because Vercel also deployed every develop push.
- Delete `ui/.github/workflows/test.yaml` (already gone with `.github/` in story 02) and don't recreate it. Its job moves into `deploy.yaml`, and its `workflow_dispatch` with a URL input becomes `e2e.yaml` for ad-hoc runs.

**Tests for the script**: `deploy/vps/test/` with a fake `docker` binary on `PATH` that records calls and simulates health states. Bats or a plain bash test runner, run in CI (`deploy` path filter from story 06) together with `shellcheck`.

## Acceptance criteria

- [ ] Given `orfarchiv-deploy deploy prod 5.1.0` with the fake docker reporting healthy, then `.env` has `UI_PROD_TAG=5.1.0`, `.env.previous` has the old tag, and the exit code is 0.
- [ ] Given the fake docker reporting unhealthy, then the old tag is restored, `compose up` is called again with it, logs are printed, and the exit code is 1.
- [ ] Given `SSH_ORIGINAL_COMMAND='deploy prod 5.1.0; rm -rf /'`, `deploy prod ../x`, `deploy staging 1.0.0` or an empty command, then the script exits 2 without calling docker.
- [ ] Given two concurrent `deploy` calls, then they run one after another (lock).
- [ ] `shellcheck deploy/vps/orfarchiv-deploy` reports no warnings. `docker compose -f deploy/vps/compose.yaml config` with an example `.env` is valid. `nginx -t` in an `nginx:stable` container with the site files and self-signed test certs passes.
- [ ] Given the nginx config in a local test (nginx container → ui image container), when requesting the same `/api/trpc/news.search?...` twice, then the second response has `X-Cache-Status: HIT`, and responses carry `Strict-Transport-Security` plus the app's security headers from story 08.
- [ ] Given a request through the local nginx, then the app sees the client IP from `X-Real-IP` (visible in the rate limiter key or a debug log line in the test).
- [ ] Given `DEPLOY_ENABLED` unset, when `release.yaml` or `develop.yaml` call `deploy.yaml`, then the deploy and e2e jobs are skipped and the calling workflow is green.
- [ ] `actionlint` passes for all new and changed workflows.

## Technical notes

- Ports 8180/8181 are proposals. Story 13 confirms that they're free (`ss -tlnp`), and the script reads them from `/etc/orfarchiv-deploy.conf`.
- Keep the MongoDB `stream` server (`db1.orfarchiv.news:27017`) untouched. The UI on the VPS uses the internal network, while M0 is still reached over the internet.
- `proxy_buffering` stays on by default. Note in a comment that `/api/mcp` (epic 0005) will need `proxy_buffering off` if it streams.
- The SSH key restriction line is documented in story 13, not in a repo file, because it contains the public key.

## Testing

- Script tests with fake docker in CI. Local nginx + ui container test via a `deploy/vps/test/compose.nginx-test.yaml`.
- The real end-to-end deploy is verified in story 13.

## Out of scope

- PR previews (story 10). Installing anything on the VPS (story 13).

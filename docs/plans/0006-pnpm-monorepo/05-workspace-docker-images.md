# 05: Docker images from the workspace

**Epic:** [0006 pnpm monorepo](README.md)
**Owner:** Claude
**Status:** Todo
**Depends on:** 03
**Size:** M — four Dockerfiles on one pattern; `pnpm deploy` and build-time env for ui need verification

## User story

As the maintainer, I want the db, relay, scraper and ui images built from the monorepo with small runtime layers, so that CI (story 07) can publish db, relay and scraper with the same image names as today, and the ui image stays a working adapter-node fallback next to Vercel.

## Description

Rewrite `db/Dockerfile`, `relay/Dockerfile`, `scraper/Dockerfile` and `ui/Dockerfile` so they build with the **repo root as context** (`docker build -f <pkg>/Dockerfile .`):

```dockerfile
ARG NODE_IMAGE=node:24-alpine
FROM ${NODE_IMAGE} AS base
RUN npm i -g pnpm@<pinned>          # or corepack enable; pin to root packageManager
WORKDIR /repo

FROM base AS build
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json .npmrc ./
RUN pnpm fetch
COPY . .
RUN pnpm install --offline --frozen-lockfile --filter <pkg>... --ignore-scripts
# ui only: ARGs below, then svelte-kit sync
RUN pnpm --filter <pkg> build
RUN pnpm deploy --filter <pkg> --prod /out

FROM ${NODE_IMAGE} AS runner
WORKDIR /app
COPY --from=build /out/node_modules ./node_modules
COPY --from=build /out/package.json ./
COPY --from=build /repo/<pkg>/<build-output> ./
USER 1000:1000 / node
```

Per package:

- **db:** runtime `node db.js` from `dist/db.js`. Create `/app/backup` owned by 1000 as today. Keep the `ENTRYPOINT ["node", "db.js"]`.
- **relay:** `dist/relay.js`, `ENTRYPOINT ["node", "relay.js"]`, `EXPOSE 8080`, `ENV PORT=8080 NODE_ENV=production`, `USER 1000:1000`. Keep the `HEALTHCHECK` on `/health`. It must keep running with a read-only root filesystem, as on the VPS.
- **scraper:** `dist/scraper.js`, `ENTRYPOINT ["node", "scraper.js"]`, `CMD ["scrape", "--poll"]`.
- **ui:** output of adapter-node (`ui/build/`) + `entrypoint.sh`, `EXPOSE 8080`, `ENV PORT=8080 NODE_ENV=production`, `USER node`. Build args (become env during build only):
  - `PUBLIC_APP_MODE` (default `prod`). develop/preview images pass `dev`.
  - `APP_COMMIT_HASH` (set by CI to the short SHA). `ui/vite.config.ts` `getCommitHash()` uses `process.env.APP_COMMIT_HASH` first and falls back to `git rev-parse`, because `.git` isn't in the build context.
  - `PUBLIC_SYNC_RELAY_URL` and `PUBLIC_SYNC_STUN_URL` (default empty, as today; sync is hidden without a relay URL).
  - Keep `USE_ADAPTER_NODE=true` and `PUBLIC_ENABLE_ANALYTICS=false`, as today.
- Add OCI labels to all four: `org.opencontainers.image.source=https://github.com/Robin-w151/orfarchiv`, `org.opencontainers.image.version` (build arg `VERSION`), `org.opencontainers.image.revision` (build arg).

A **root `.dockerignore`** replaces the per-package ones: `**/node_modules`, `.git`, `**/dist`, `ui/build`, `ui/.svelte-kit`, `ui/storybook-static`, `**/.env.local`, `**/.env*.local`, `docs/`, `.devcontainer/`, `ui/playwright-report`, `ui/test-results`, `ui/.sonda`. Keep the committed `ui/.env` out of the image (it holds dev defaults). Check whether the build needs it: `env.ts` requires `PUBLIC_APP_MODE` at build time, and that comes from the build arg.

Delete `ui/build-docker.sh`. Add root scripts `docker:build:db|relay|scraper|ui` (`docker build -f ui/Dockerfile -t orfarchiv-ui .`) for local builds.

## Acceptance criteria

- [ ] Given the repo root, when running `docker build -f db/Dockerfile -t orfarchiv-db .` (and relay, scraper, ui), then all four build for `linux/amd64`. A `docker buildx build --platform linux/arm64` also succeeds for ui.
- [ ] Given the db image, when running `docker run --rm orfarchiv-db --help`, then the CLI help is printed. The same holds for scraper.
- [ ] Given `docker run --rm --read-only --tmpfs /tmp -p 8090:8080 orfarchiv-relay`, then `curl -s localhost:8090/health` returns `"status":"ok"` and the container becomes `healthy`.
- [ ] Given the ui image on the devcontainer network with `ORFARCHIV_DB_URL` set, when opening `http://localhost:<port>/`, then the news list loads. Einstellungen → Info shows the version and, with `PUBLIC_APP_MODE=dev`, the commit hash passed as build arg.
- [ ] Given the ui image, when listing `/app/node_modules`, then devDependencies such as `vite`, `storybook` and `@playwright/test` are absent. The image is not larger than the current locally built image (record both sizes in the PR).
- [ ] Given `ORFARCHIV_DB_URL_FILE=/run/secrets/x`, when the container starts, then `entrypoint.sh` still exports `ORFARCHIV_DB_URL` from the file.
- [ ] Given a code-only change in `ui/src`, when rebuilding, then the `pnpm fetch` layer is reused from cache.

## Technical notes

- `pnpm deploy` on workspaces: pnpm 10 needs `inject-workspace-packages=true` (or `--legacy`) for `pnpm deploy`. Choose one and document it in `.npmrc`. `@orfarchiv/shared` is bundled into the build outputs anyway, so its presence in runtime `node_modules` is harmless.
- `bun` must not end up in the runtime image (it's a devDependency in db/scraper).
- The ui build runs `svelte-kit sync`, `vite build` (with `Sonda` and the PWA plugin). Watch the memory needed in CI for multi-arch builds under QEMU.

## Testing

- Build and smoke-run all four images locally per the acceptance criteria.
- Compare `docker image ls` sizes before and after.

## Out of scope

- Building/pushing in CI (story 07). Publishing a ui image (ui stays on Vercel).

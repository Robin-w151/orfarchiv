# Epic 0006: pnpm monorepo and self-hosted UI

**Status:** Planned
**Created:** 2026-12-01

## Summary

ORF Archiv is spread over five GitHub repositories: the root `orfarchiv` repo, plus `orfarchiv-db`, `orfarchiv-scraper`, `orfarchiv-shared` and `orfarchiv-ui` as git submodules. `shared` is also nested as a second-level submodule inside `db`, `scraper` and `ui`. Every change to shared code means a commit in `shared`, a submodule bump in each consumer, and a "bump submodules" commit in the root. This epic merges all of it into the root `orfarchiv` repo as one pnpm workspace, keeping the full git history. CI, releases and Docker images come from that one repo. At the same time the UI moves from Vercel to Docker containers on the existing VPS, behind the host nginx that already serves `db1.orfarchiv.news` and `relay.orfarchiv.news`. Production, `develop` and a preview per pull request all run on the VPS.

## Goals

- **G1 One repo.** `db`, `scraper`, `shared` and `ui` are folders of `Robin-w151/orfarchiv`, with no `.gitmodules` and no gitlinks. `git log -- ui/` shows the commits from before the migration. Old release tags exist in changesets' format (`ui@5.0.0`, `db@1.9.0`, …). The four old repos are archived.
- **G2 One workspace.** `pnpm install` at the root installs everything. `pnpm lint`, `pnpm test`, `pnpm build` and `pnpm check` at the root pass. `shared` is the workspace package `@orfarchiv/shared`, so a change to it is used by every consumer at once, with no bump commit.
- **G3 One pipeline.** PRs into `develop` and `main` run the checks for the packages they touch. Packages are versioned with changesets: a Version Packages PR on `develop` bumps versions and changelogs, and promoting `develop` to `main` tags `<pkg>@<version>`, creates GitHub releases and publishes `ghcr.io/robin-w151/orfarchiv-{db,scraper,ui}` from the monorepo. A change in `shared` bumps its consumers.
- **G4 Self-hosted UI.** `https://orfarchiv.news` and `https://develop.orfarchiv.news` are served by `orfarchiv-ui` containers on the VPS through host nginx with Let's Encrypt certificates. A `ui` release on `main` deploys production. Every push to `develop` that touches `ui/` or `shared/` deploys develop. Rolling back is one command.
- **G5 PR previews.** Every PR from this repo that touches `ui/`, `shared/` or the lockfile gets a preview at `https://pr-<N>.preview.orfarchiv.news`, linked from the PR. It updates on every push and is removed, along with its image tags, when the PR closes. Playwright runs against every preview, against develop and against production after each deploy.
- **G6 No Vercel.** `adapter-vercel`, `@vercel/analytics`, `@vercel/speed-insights`, `vercel.json` and the Vercel build scripts are gone. The security headers from `vercel.json` are still sent, now by the app. The Vercel project is deleted.

## Non-goals

- Zero-downtime (blue/green) deploys. A redeploy restarts the container and may cause a few seconds of 502s. Good enough for this site.
- A CDN in front of the VPS. nginx caches the `s-maxage` tRPC responses (story 09), which replaces the most important thing Vercel's CDN did here.
- A replacement for Vercel Analytics or Speed Insights. They are removed. Self-hosted analytics could be a follow-up epic.
- Changing how `db`, `scraper`, MongoDB and the embedding server run on the VPS. Only the source of their images changes (same image names, now built by the monorepo).
- Build orchestration such as Turborepo or Nx. With four packages, pnpm filters are enough.
- Updating epics 0004 and 0005, which still assume Vercel and separate repos (see Risks).
- Auto-deploying `db` and `scraper`. They keep being updated by hand in the existing VPS compose file.

## Background & context

**Repos today** (submodules of the root, see [.gitmodules](../../../.gitmodules)):

| Repo | Commits / tags | Branches | Notes |
|------|----------------|----------|-------|
| `orfarchiv-db` | 310 / 136 | `main` | Bun CLI (`src/index.ts`), Vite SSR build, image `ghcr.io/robin-w151/orfarchiv-db` |
| `orfarchiv-scraper` | 393 / 170 | `main` | Bun CLI, integration tests against MongoDB (`test.sh`), image `ghcr.io/robin-w151/orfarchiv-scraper` |
| `orfarchiv-shared` | 8 / 0 | `main` | TS source only, no build. Consumed as a **nested submodule** at `db/src/shared/common`, `scraper/src/shared/common` and `ui/src/lib/shared/common`, imported as `#common/*` (subpath `imports` in each `package.json`). 30 importing files in total |
| `orfarchiv-ui` | 1068 / 473 | `develop` (default, `next` prereleases), `main` | SvelteKit 3. `develop` is 158 commits ahead of `main` (v5.0.0-next.23 vs v4.15.1), and `main` has nothing that `develop` lacks |
| `orfarchiv` (root) | ~1340 / 0 | `main` | Epics in `docs/plans/`, devcontainer, `install-deps.sh`, "bump submodules" commits |

All packages use npm 11 (`packageManager: npm@11.11.0`) with their own `package-lock.json`, husky, commitlint, lint-staged, prettier, ESLint and a `.github/` with CI, semantic-release and Dependabot. Installs go through Aikido safe-chain (`aikido-npm`). Several dev tool versions are the same everywhere (effect 4.1.1, mongodb 7.8.0, vitest 5.0.5, eslint 10.14.0, prettier 3.9.10). `db` uses TypeScript 5.9.3, the others 6.0.3.

**UI hosting today.** [ui/vite.config.ts](../../../ui/vite.config.ts) uses `adapter-vercel`, or `adapter-node` when `USE_ADAPTER_NODE=true`. Vercel deploys production from `main`, `develop.orfarchiv.news` from `develop`, and a preview per PR. [ui/scripts/trigger-new-build.js](../../../ui/scripts/trigger-new-build.js) is Vercel's "ignored build step". [ui/vercel.json](../../../ui/vercel.json) adds security headers (including `Permissions-Policy`) for `/` only, plus a rewrite for `/api/vitals`. `EnableAnalytics.svelte` injects Vercel Analytics and Speed Insights when `PUBLIC_ENABLE_ANALYTICS=true`. The [ui/Dockerfile](../../../ui/Dockerfile) (adapter-node, port 8080, `entrypoint.sh` with `*_FILE` secret support) exists but is only built locally (`build-docker.sh`). No CI publishes a UI image. `.github/workflows/test.yaml` runs Playwright on Vercel's `deployment_status` events, and `playwright.config.ts` sends `x-vercel-skip-toolbar`. tRPC queries send `Cache-Control: max-age=0, s-maxage=300` (and a longer `s-maxage` for content) in [ui/src/lib/backend/trpc/router.ts](../../../ui/src/lib/backend/trpc/router.ts), which Vercel's CDN honours. The rate limiter keys on `event.getClientAddress()` (`router.ts:104`). Behind nginx with adapter-node that would be nginx's address unless `ADDRESS_HEADER` is set. `Info.svelte` says "Gehostet bei Vercel" and links the version to `orfarchiv-ui/tree/v<version>`.

**VPS today** (epics [0001](../0001-self-hosted-db/README.md) story 07, [0004](../0004-bookmark-device-sync/README.md) story 04): Docker Compose in a hand-managed `<compose-dir>` (MongoDB `orfarchiv-db` on `orfarchiv-db-network`, scraper, embedding server), host nginx with `sites-available`/`sites-enabled` plus a `stream {}` block, certbot with the deploy hook `/etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh`, and a hand-kept iptables firewall (not ufw). Images come from ghcr.io, and the scraper image needs `docker login ghcr.io`.

**Certificates for previews.** Let's Encrypt does issue wildcard certificates, but only through the DNS-01 challenge: certbot writes a TXT record through the DNS provider's API, or through a CNAME-delegated `_acme-challenge` zone. HTTP-01, which certbot uses on the VPS today, can't issue wildcards.

## Proposed approach

**1. Freeze and import with history (01, 02).** Ship ui v5 to production on Vercel first so that `main` equals `develop` in every repo. Then rewrite each repo into its folder with `git filter-repo --to-subdirectory-filter <pkg> --tag-rename 'v:<pkg>@'` and merge it into the root with `--allow-unrelated-histories`, replacing the submodule gitlinks. filter-repo is deterministic, so in-flight branches (`feat/bookmark-device-sync` in `ui`, `shared` and root) can be rewritten the same way later and still share history with the import.

**2. Layout: keep the folders.** `db/`, `scraper/`, `shared/` and `ui/` stay where they are, so links in `docs/plans/`, `.vscode`, the devcontainer and muscle memory keep working. (Alternative `apps/` + `packages/`: more conventional, but it moves every path for no functional gain.)

**3. pnpm workspace (03, 04).** Root `package.json` (private) + `pnpm-workspace.yaml` with a `catalog:` for the versions shared by all packages, the merged `overrides`, and an allow-list for dependencies with install scripts (`bun`, `esbuild`, …). `shared` becomes `@orfarchiv/shared` (`exports: { "./*": "./src/*.ts" }`, still TS source, no build), a `workspace:*` dependency of the consumers. The 30 `#common/...` imports are rewritten to `@orfarchiv/shared/...`. husky, commitlint and lint-staged move to the root (one `.husky/`). Each package keeps its own ESLint, prettier, tsconfig and vitest config.

**4. Images from the workspace (05).** Each Dockerfile builds with the repo root as context: `pnpm fetch` for layer caching, `pnpm --filter <pkg>... build`, then `pnpm deploy --filter <pkg> --prod` for a slim runtime `node_modules`. Image names stay the same.

**5. CI and releases (06, 07).** One `ci.yaml` that runs only the jobs for changed packages (any change in `shared/` or the lockfile runs all of them), with a single `ci-ok` job for branch protection. Releases move from semantic-release to **changesets** (user decision): PRs add a changeset file, `changesets/action` keeps a Version Packages PR open against `develop` (bumps `package.json`, writes `CHANGELOG.md`, verified commits via the GitHub API), and on `main` `changeset publish` tags every version that has no tag yet and creates GitHub releases. Then the image job builds those packages. All packages are private, so nothing goes to npm. `shared` is versioned so its bumps cascade to consumers (`workspace:^`). Branches: `develop` is the default and integration branch, `main` is production. ui's `next` prereleases are dropped, because develop is deployed from `develop-<sha>` images (story 09). A CI job warns (without failing) when a package changed without a changeset.

**6. Drop Vercel from the app (08).** Remove `adapter-vercel` and the `USE_ADAPTER_NODE` switch, analytics, `vercel.json` (headers move to a new `src/hooks.server.ts`, applied to every response), Vercel scripts and headers.

**7. Deploy on the VPS (09, 10, 11, 13).**

```
                 ┌───────────── VPS ─────────────────────────────────────────────┐
browser ──TLS──▶ │ host nginx :443                                               │
                 │  orfarchiv.news            ─▶ 127.0.0.1:8180  ui-prod         │
                 │  develop.orfarchiv.news    ─▶ 127.0.0.1:8181  ui-develop      │
                 │  pr-N.preview.orfarchiv.news ─▶ 127.0.0.1:(20000+N) ui-pr-N   │
                 │  (proxy_cache for /api/trpc GETs, HSTS, X-Real-IP, X-Fwd-*)    │
                 │                                                               │
                 │ ui containers ──docker net orfarchiv-db-network──▶ orfarchiv-db, embeddings
                 └───────────────────────────────────────────────────────────────┘
GitHub Actions ──ssh (forced command)──▶ /usr/local/bin/orfarchiv-deploy
```

- `deploy/vps/` in the repo holds the compose file for `ui-prod` + `ui-develop` (own compose project in `/opt/orfarchiv-ui`, joined to the existing `orfarchiv-db-network` so the UI reaches MongoDB and the embedding server by name instead of over public TLS), env templates, nginx site configs and the deploy script.
- The deploy script is the only thing CI can run on the VPS: a dedicated `orfarchiv-deploy` user whose SSH key is pinned to it with `command="…"` in `authorized_keys`. It accepts only `deploy prod|develop <tag>`, `preview up|down <N> [tag]`, `preview prune <open PRs>` and `status`. It validates arguments, pulls, restarts, waits for the health check and rolls back to the previous tag if the new one is unhealthy.
- Images: production uses the release version (`ui:5.1.0`), develop uses `ui:develop-<sha>`, previews use `ui:pr-<N>-<sha>`. develop and previews are built with `PUBLIC_APP_MODE=dev`.
- Previews: wildcard DNS `*.preview.orfarchiv.news` and a wildcard cert via DNS-01 (story 11). One nginx server block with a regex `server_name` maps `pr-N` to port `20000+N`, so adding a preview needs no nginx change. Previews are limited in number and memory. Only PRs from this repo get one (fork and Dependabot PRs have no secrets).
- `deploy.yaml` is a reusable workflow, gated by the repo variable `DEPLOY_ENABLED`, so the monorepo can be merged before the VPS is ready. Playwright runs after each deploy and replaces `test.yaml`.

**8. Cutover (12, 13, 14).** Land the monorepo on GitHub and archive the old repos. Then set up the VPS, move `develop.orfarchiv.news` first, and test production on the VPS with `curl --resolve` while DNS still points to Vercel. Finally switch the apex DNS records, keep Vercel as a DNS-level rollback for 7 days, and delete it.

**Alternatives considered.** *Fresh copy without history:* simpler, but loses blame and `git log` per folder, so it was rejected (user decision). *Traefik with Docker labels for previews:* removes the port mapping, but adds a second reverse proxy next to the existing host nginx. *Per-PR certificates through HTTP-01:* no DNS API needed, but it costs one issuance per PR, risks hitting rate limits, and the preview is slower to come up. Kept as the fallback in story 11. *semantic-release per package (the original plan):* keeps fully automatic releases from conventional commits, but needs a third-party monorepo plugin of uncertain compatibility, can't cascade shared changes to consumers, and needs signed release commits pushed past branch protection. Rejected in favour of changesets. The cost: each releasable PR needs a changeset, Dependabot PRs need one added by hand, and releases need the Version Packages PR merged.

## Stories

| # | Story | Owner | Size | Depends on | Status |
|---|-------|-------|------|------------|--------|
| 01 | [Freeze the sub-repos](01-freeze-sub-repos.md) | Human | S | – | Todo |
| 02 | [Import repo histories](02-import-repo-histories.md) | Claude | M | 01 | Todo |
| 03 | [pnpm workspace and shared package](03-pnpm-workspace.md) | Claude | L | 02 | Todo |
| 04 | [Root dev tooling](04-root-dev-tooling.md) | Claude | S | 03 | Todo |
| 05 | [Docker images from the workspace](05-workspace-docker-images.md) | Claude | M | 03 | Todo |
| 06 | [Monorepo CI checks](06-monorepo-ci-checks.md) | Claude | M | 04 | Todo |
| 07 | [Per-package releases with changesets](07-releases-and-images.md) | Claude | M | 05, 06 | Todo |
| 08 | [Remove Vercel from the UI](08-remove-vercel-from-ui.md) | Claude | M | 03 | Todo |
| 09 | [VPS deploy tooling and workflow](09-vps-deploy-tooling.md) | Claude | L | 07, 08 | Todo |
| 10 | [PR preview deployments](10-pr-previews.md) | Claude | M | 09 | Todo |
| 11 | [DNS-01 certificates and preview DNS](11-dns01-certificates.md) | Human | M | – | Todo |
| 12 | [Land the monorepo on GitHub](12-land-monorepo.md) | Human | L | 10 | Todo |
| 13 | [VPS setup and develop cutover](13-vps-setup.md) | Human | L | 11, 12 | Todo |
| 14 | [Production cutover and Vercel removal](14-production-cutover.md) | Human | M | 13 | Todo |
| 15 | [Final review and test](15-final-review-and-test.md) | Human | M | 14 | Todo |

**Size overview:** 2×S, 9×M, 4×L (15 stories) — Claude: 1×S, 6×M, 2×L; Human: 1×S, 3×M, 2×L. The epic is larger than usual, because the repo merge and the hosting move share the CI/CD rebuild and are cheaper to do together than one after the other. Largest risks: **03** (pnpm's strict `node_modules` can surface undeclared dependencies in SvelteKit/Storybook/Vite), **09** (the deploy script touches live containers), **12** (merging must keep the imported history, and ghcr package access has to be moved), **13** (live nginx and DNS on a VPS that also serves MongoDB and the relay).

## Story order

```mermaid
flowchart TD
  S01["01 Freeze the sub-repos - S"] --> S02["02 Import repo histories - M"]
  S02 --> S03["03 pnpm workspace and shared package - L"]
  S03 --> S04["04 Root dev tooling - S"]
  S03 --> S05["05 Docker images from the workspace - M"]
  S03 --> S08["08 Remove Vercel from the UI - M"]
  S04 --> S06["06 Monorepo CI checks - M"]
  S05 --> S07["07 Per-package releases with changesets - M"]
  S06 --> S07
  S07 --> S09["09 VPS deploy tooling and workflow - L"]
  S08 --> S09
  S09 --> S10["10 PR preview deployments - M"]
  S10 --> S12["12 Land the monorepo on GitHub - L"]
  S11["11 DNS-01 certificates and preview DNS - M"] --> S13["13 VPS setup and develop cutover - L"]
  S12 --> S13
  S13 --> S14["14 Production cutover and Vercel removal - M"]
  S14 --> S15["15 Final review and test - M"]
  classDef claude fill:#e8f0fe,stroke:#4a6fd1
  classDef human fill:#fff4e5,stroke:#d18a00
  class S02,S03,S04,S05,S06,S07,S08,S09,S10 claude
  class S01,S11,S12,S13,S14,S15 human
  click S01 "./01-freeze-sub-repos.md"
  click S02 "./02-import-repo-histories.md"
  click S03 "./03-pnpm-workspace.md"
  click S04 "./04-root-dev-tooling.md"
  click S05 "./05-workspace-docker-images.md"
  click S06 "./06-monorepo-ci-checks.md"
  click S07 "./07-releases-and-images.md"
  click S08 "./08-remove-vercel-from-ui.md"
  click S09 "./09-vps-deploy-tooling.md"
  click S10 "./10-pr-previews.md"
  click S11 "./11-dns01-certificates.md"
  click S12 "./12-land-monorepo.md"
  click S13 "./13-vps-setup.md"
  click S14 "./14-production-cutover.md"
  click S15 "./15-final-review-and-test.md"
```

Story 11 has no dependencies and can be done at any time, ideally early, because it also lowers the DNS TTLs needed for the cutover.

## Risks & open questions

- **TODO: confirm DNS provider of `orfarchiv.news`** and whether certbot has a DNS plugin for it (story 11). If not, `_acme-challenge` gets CNAME-delegated to a zone at a provider with an API, or previews fall back to per-host HTTP-01 certs.
- **TODO: confirm `www.orfarchiv.news`.** Does Vercel serve or redirect it today? If yes, the cert and nginx config need it too (stories 09, 11, 14).
- **TODO: confirm the actual Docker network name** of `orfarchiv-db-network` (compose prefixes it with the project name), the embedding server's service name, and that ports 8180, 8181 and 20000–29999 are free on the VPS (story 13).
- **TODO: confirm the VPS resources** for up to 2 + 5 UI containers (default limit: 5 previews, 512 MB each).
- **TODO: confirm which env values Vercel previews use today** (DB URLs, `PUBLIC_APP_MODE`). The plan assumes previews share develop's env.
- **TODO: confirm how certbot is installed** (snap vs apt). It decides how the DNS plugin is installed (story 11).
- **pnpm strictness (03).** Undeclared dependencies that npm's flat `node_modules` hid will fail. Fix them by declaring them. `shamefully-hoist` is allowed only as a documented last resort.
- **Changesets details (07).** Two things need verifying: that a `shared`-only changeset bumps consumers with `workspace:^` (fallback: list the consumers in the changeset), and that `changeset publish` tags private packages. The Version Packages PR needs a PAT/App token (`CHANGESETS_TOKEN`), because PRs opened with `GITHUB_TOKEN` don't trigger CI. Releasing is no longer automatic: a forgotten changeset means the change waits for the next release (mitigated by the CI warning).
- **ghcr package access (12).** The existing `orfarchiv-db` and `orfarchiv-scraper` packages belong to their old repos. Pushes from the monorepo fail until the package settings grant `orfarchiv` write access. Private packages count against the GitHub Packages storage quota, which is why story 10 deletes PR image tags.
- **Hotfixes between archive and cutover.** Once the old `orfarchiv-ui` repo is archived (12), Vercel can't deploy anymore. Keep 12 → 14 short, or unarchive temporarily for an emergency.
- **No CDN.** Every request now reaches the VPS. nginx `proxy_cache` covers the cached tRPC calls, and adapter-node serves precompressed, immutable static assets. If nginx doesn't honour `s-maxage` from the upstream header, story 09 uses `X-Accel-Expires` or `proxy_cache_valid` instead (TODO: verify while implementing).
- **Security of previews.** Previews run PR code on the production VPS, on the same Docker network as MongoDB. Mitigations: same-repo PRs only, read-only rootfs, memory limit, no extra privileges, the develop env (TODO: confirm whether that env needs a read-only DB user).
- **Docker group = root.** The `orfarchiv-deploy` user is in the `docker` group. The forced command limits what the CI key can do, but if the VPS user itself is compromised, so is the host. That is acceptable for a single-maintainer VPS. A rootless alternative is out of scope.
- **Epics 0004 and 0005** assume Vercel (env vars in the Vercel UI, per-instance rate limits, a separate relay repo). After this epic they should be updated: env vars go into `/opt/orfarchiv-ui/env/*.env`, the relay becomes a workspace package, and `/api/mcp` streaming needs `proxy_buffering off` in nginx. This is a follow-up and isn't changed here.

## Assumptions

- History is kept (user decision). Branch model: `develop` (default) + `main` (user decision). Per-PR previews are wanted (user decision). Versioning with changesets and no more ui `next` prereleases (user decision).
- ui v5 is released to production on Vercel before the import (story 01), so the monorepo starts with `main` == `develop`.
- Image names and tags stay `ghcr.io/robin-w151/orfarchiv-<pkg>:<version>` / `latest`, so the hand-managed VPS compose file for `db`/`scraper` doesn't change.
- The VPS can reach ghcr.io and keeps its existing nginx/certbot/iptables setup. No new public ports are needed (443/80 already open).
- In `Info.svelte`, the "Gehostet bei Vercel" row is removed rather than replaced.
- Node stays at 24.x. pnpm is pinned via `packageManager` (current stable major at implementation time).
- Aikido safe-chain supports pnpm (`aikido-pnpm`). TODO: verify in story 03; otherwise use plain pnpm with its `minimumReleaseAge` setting as the supply-chain guard.

## Definition of done

- All stories done, including the final human checkpoint ([15 Final review and test](15-final-review-and-test.md)) passed and signed off by the user.
- Goals G1–G6 verified in production.
- The old repos are archived, the Vercel project is deleted, and `orfarchiv.news` has been served from the VPS for at least 7 days without a rollback.
- Root `.claude/CLAUDE.md` no longer mentions submodules.

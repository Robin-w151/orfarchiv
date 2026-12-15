# Epic 0006: pnpm monorepo

**Status:** Planned
**Created:** 2026-12-01

## Summary

ORF Archiv is spread over six GitHub repositories: the root `orfarchiv` repo, plus `orfarchiv-db`, `orfarchiv-relay`, `orfarchiv-scraper`, `orfarchiv-shared` and `orfarchiv-ui` as git submodules. `shared` is also nested as a second-level submodule inside `db`, `relay`, `scraper` and `ui`. Every change to shared code means a commit in `shared`, a submodule bump in each consumer, and a "bump submodules" commit in the root. This epic merges all of it into the root `orfarchiv` repo as one pnpm workspace, keeping the full git history. CI, versioning (changesets) and Docker images come from that one repo. Vercel keeps hosting the UI, now building it from the `ui/` folder of the monorepo.

## Goals

- **G1 One repo.** `db`, `relay`, `scraper`, `shared` and `ui` are folders of `Robin-w151/orfarchiv`, with no `.gitmodules` and no gitlinks. `git log -- ui/` shows the commits from before the migration. Old release tags exist in changesets' format (`ui@5.0.0`, `db@1.9.0`, …). The five old repos are archived.
- **G2 One workspace.** `pnpm install` at the root installs everything. `pnpm lint`, `pnpm test`, `pnpm build` and `pnpm check` at the root pass. `shared` is the workspace package `@orfarchiv/shared`, so a change to it is used by every consumer at once, with no bump commit.
- **G3 One pipeline.** PRs into `develop` and `main` run the checks for the packages they touch. Packages are versioned with changesets: a Version Packages PR on `develop` bumps versions and changelogs, and promoting `develop` to `main` tags `<pkg>@<version>`, creates GitHub releases and publishes `ghcr.io/robin-w151/orfarchiv-{db,relay,scraper}` from the monorepo. A change in `shared` bumps its consumers.
- **G4 Vercel from the monorepo.** The existing Vercel project builds `ui/` from `Robin-w151/orfarchiv`: production on ui releases merged to `main`, `develop.orfarchiv.news` on develop pushes that touch `ui/` or `shared/`, and a preview per PR. `www.orfarchiv.news` keeps working. Playwright keeps running against every Vercel deployment.

## Non-goals

- Moving the UI off Vercel. (An earlier version of this plan moved it to Docker on the VPS. That was dropped.)
- Changing how `db`, `relay`, `scraper`, MongoDB and the embedding server run on the VPS. Only the source of their images changes (same image names, now built by the monorepo).
- Publishing a ui Docker image. The ui Dockerfile stays a buildable adapter-node fallback, as today.
- Build orchestration such as Turborepo or Nx. With five packages, pnpm filters are enough.
- Updating epic 0005 (see Risks).

## Background & context

**Repos today** (submodules of the root, see [.gitmodules](../../../.gitmodules)):

| Repo | Commits / tags | Branches | Notes |
|------|----------------|----------|-------|
| `orfarchiv-db` | 310 / 136 | `main` | Bun CLI (`src/index.ts`), Vite SSR build, image `ghcr.io/robin-w151/orfarchiv-db` |
| `orfarchiv-relay` | 4 / 1 | `main` | Stateless WebSocket relay for bookmark sync ([epic 0004](../0004-bookmark-device-sync/README.md)), Node + Effect, Vite SSR build, public image `ghcr.io/robin-w151/orfarchiv-relay`, runs on the VPS at `relay.orfarchiv.news` |
| `orfarchiv-scraper` | 393 / 170 | `main` | Bun CLI, integration tests against MongoDB (`test.sh`), image `ghcr.io/robin-w151/orfarchiv-scraper` |
| `orfarchiv-shared` | 9 / 0 | `main` | TS source only, no build. Consumed as a **nested submodule** at `db/src/shared/common`, `relay/src/shared/common`, `scraper/src/shared/common` and `ui/src/lib/shared/common`, imported as `#common/*` (subpath `imports` in each `package.json`). 38 importing files in total |
| `orfarchiv-ui` | 1072 / 475 | `develop` (default, `next` prereleases), `main` | SvelteKit 3 on Vercel. `develop` is 162 commits ahead of `main` (v5.0.0-next.25 vs v4.15.1), and `main` has nothing that `develop` lacks |
| `orfarchiv` (root) | ~1340 / 0 | `main` | Epics in `docs/plans/`, devcontainer, `install-deps.sh`, "bump submodules" commits |

All packages use npm 11 (`packageManager: npm@11.11.0`) with their own `package-lock.json`, husky, commitlint, lint-staged, prettier, ESLint and a `.github/` with CI, semantic-release and Dependabot. Installs go through Aikido safe-chain (`aikido-npm`). Several dev tool versions are the same everywhere (effect 4.1.1, mongodb 7.8.0, vitest 5.0.5, eslint 10.14.0, prettier 3.9.10). `db` uses TypeScript 5.9.3, the others 6.0.3.

**UI on Vercel today.** The Vercel project is connected to `orfarchiv-ui` and builds from its root with npm and `adapter-vercel` ([ui/vite.config.ts](../../../ui/vite.config.ts)). Production comes from `main`, `develop.orfarchiv.news` from `develop`, and previews from PRs. [ui/scripts/trigger-new-build.js](../../../ui/scripts/trigger-new-build.js) is the ignored build step: on `main`/`develop` it builds only `chore(release):` commits, and on other branches it always builds. [ui/vercel.json](../../../ui/vercel.json) adds security headers and a `/api/vitals` rewrite. `ui/.github/workflows/test.yaml` runs Playwright on Vercel's `deployment_status` events. Env vars live in the Vercel project.

## Proposed approach

**1. Freeze and import with history (01, 02).** First ship ui v5 to production on Vercel (user decision; story 01 has the release runbook), so that `main` equals `develop` in ui and the new app version is proven before the repo changes. Then rewrite each repo into its folder with `git filter-repo --to-subdirectory-filter <pkg> --tag-rename 'v:<pkg>@'`, and merge it into the root with `--allow-unrelated-histories`, replacing the submodule gitlinks. filter-repo is deterministic, so in-flight branches (none as of 2026-12-15) and hotfixes made during the freeze can be rewritten the same way later and still share history with the import.

**2. Layout: keep the folders.** `db/`, `relay/`, `scraper/`, `shared/` and `ui/` stay where they are, so links in `docs/plans/`, `.vscode`, the devcontainer and muscle memory keep working. (Alternative `apps/` + `packages/`: more conventional, but it moves every path for no functional gain.)

**3. pnpm workspace (03, 04).** Root `package.json` (private) + `pnpm-workspace.yaml` with a `catalog:` for the versions shared by all packages, the merged `overrides`, and an allow-list for dependencies with install scripts (`bun`, `esbuild`, …). `shared` becomes `@orfarchiv/shared` (`exports: { "./*": "./src/*.ts" }`, still TS source, no build), a `workspace:^` dependency of the consumers. The 38 `#common/...` imports are rewritten to `@orfarchiv/shared/...`. husky, commitlint and lint-staged move to the root (one `.husky/`). Each package keeps its own ESLint, prettier, tsconfig and vitest config.

**4. Images from the workspace (05).** Each Dockerfile builds with the repo root as context: `pnpm fetch` for layer caching, `pnpm --filter <pkg>... build`, then `pnpm deploy --filter <pkg> --prod` for a slim runtime `node_modules`. Image names stay the same.

**5. CI and releases (06, 07).** One `ci.yaml` that runs only the jobs for changed packages (any change in `shared/` or the lockfile runs all of them), with a single `ci-ok` job for branch protection. `test.yaml` (Playwright on Vercel deployments) moves to the root. Releases move from semantic-release to **changesets** (user decision): PRs add a changeset file, `changesets/action` keeps a Version Packages PR open against `develop` (bumps `package.json`, writes `CHANGELOG.md`, verified commits via the GitHub API), and on `main` `changeset publish` tags every version that has no tag yet and creates GitHub releases. Then db/relay/scraper images are built. All packages are private, so nothing goes to npm. Branches: `develop` is the default and integration branch, `main` is production. ui's `next` prereleases are dropped. A CI job warns (without failing) when a package changed without a changeset.

**6. Vercel from the monorepo (08, 10).** The same Vercel project switches its Git connection to `Robin-w151/orfarchiv` with Root Directory `ui`, pnpm via Corepack (`ENABLE_EXPERIMENTAL_COREPACK=1`) and files outside the root directory included, so `@orfarchiv/shared` is available. Domains and env vars stay. A new ignored build step replaces the release-commit rule, since changesets has no release commits: `main` builds when `ui/package.json`'s version changed, `develop` and PR branches build when `ui/`, `shared/` or the lockfile changed, and anything uncertain builds. The old repos are archived once Vercel deploys from the monorepo.

**Alternatives considered.** *Fresh copy without history:* simpler, but loses blame and `git log` per folder, so it was rejected (user decision). *semantic-release per package:* keeps fully automatic releases from conventional commits, but needs a third-party monorepo plugin of uncertain compatibility, can't cascade shared changes to consumers, and needs signed release commits pushed past branch protection. Rejected in favour of changesets (user decision). *A new Vercel project for the monorepo:* clean start, but domains, env vars and deployment history would have to be moved. Switching the Git repo of the existing project keeps all of that. *Self-hosting the UI on the VPS:* dropped from this epic (user decision).

## Stories

| # | Story | Owner | Size | Depends on | Status |
|---|-------|-------|------|------------|--------|
| 01 | [Release ui v5 and freeze the sub-repos](01-release-v5-and-freeze.md) | Human | M | – | Todo |
| 02 | [Import repo histories](02-import-repo-histories.md) | Claude | M | 01 | Todo |
| 03 | [pnpm workspace and shared package](03-pnpm-workspace.md) | Claude | L | 02 | Todo |
| 04 | [Root dev tooling](04-root-dev-tooling.md) | Claude | S | 03 | Todo |
| 05 | [Docker images from the workspace](05-workspace-docker-images.md) | Claude | M | 03 | Todo |
| 06 | [Monorepo CI checks](06-monorepo-ci-checks.md) | Claude | M | 04 | Todo |
| 07 | [Per-package releases with changesets](07-releases-and-images.md) | Claude | M | 05, 06 | Todo |
| 08 | [Vercel build from the monorepo](08-vercel-monorepo-build.md) | Claude | M | 03 | Todo |
| 09 | [Land the monorepo on GitHub](09-land-monorepo.md) | Human | M | 07, 08 | Todo |
| 10 | [Connect Vercel to the monorepo and archive](10-connect-vercel-and-archive.md) | Human | M | 09 | Todo |
| 11 | [Final review and test](11-final-review-and-test.md) | Human | M | 10 | Todo |

**Size overview:** 1×S, 9×M, 1×L (11 stories) — Claude: 1×S, 5×M, 1×L; Human: 4×M. Largest risks: **01** (a large production release with a breaking API change), **03** (pnpm's strict `node_modules` can surface undeclared dependencies in SvelteKit/Storybook/Vite), **08/10** (Vercel's monorepo build with pnpm and files outside the root directory can only be fully verified on Vercel), **09** (merging must keep the imported history, and ghcr package access has to be moved).

## Story order

```mermaid
flowchart TD
  S01["01 Release ui v5 and freeze the sub-repos - M"] --> S02["02 Import repo histories - M"]
  S02 --> S03["03 pnpm workspace and shared package - L"]
  S03 --> S04["04 Root dev tooling - S"]
  S03 --> S05["05 Docker images from the workspace - M"]
  S03 --> S08["08 Vercel build from the monorepo - M"]
  S04 --> S06["06 Monorepo CI checks - M"]
  S05 --> S07["07 Per-package releases with changesets - M"]
  S06 --> S07
  S07 --> S09["09 Land the monorepo on GitHub - M"]
  S08 --> S09
  S09 --> S10["10 Connect Vercel to the monorepo and archive - M"]
  S10 --> S11["11 Final review and test - M"]
  classDef claude fill:#e8f0fe,stroke:#4a6fd1
  classDef human fill:#fff4e5,stroke:#d18a00
  class S02,S03,S04,S05,S06,S07,S08 claude
  class S01,S09,S10,S11 human
  click S01 "./01-release-v5-and-freeze.md"
  click S02 "./02-import-repo-histories.md"
  click S03 "./03-pnpm-workspace.md"
  click S04 "./04-root-dev-tooling.md"
  click S05 "./05-workspace-docker-images.md"
  click S06 "./06-monorepo-ci-checks.md"
  click S07 "./07-releases-and-images.md"
  click S08 "./08-vercel-monorepo-build.md"
  click S09 "./09-land-monorepo.md"
  click S10 "./10-connect-vercel-and-archive.md"
  click S11 "./11-final-review-and-test.md"
```

## Risks & open questions

- **pnpm strictness (03).** Undeclared dependencies that npm's flat `node_modules` hid will fail. Fix them by declaring them. `shamefully-hoist` is allowed only as a documented last resort.
- **Vercel monorepo build (08, 10).** Running pnpm from `ui/` must find the workspace root, the pnpm version must come from `packageManager` (Corepack env var), and `shared/` must be included in the build. Story 08 verifies this with `vercel build` locally where possible. Story 10 has a rollback to the old repo connection, and the running production deployment is never affected.
- **Ignored build step on shallow clones (08).** Vercel clones with a small depth. The script builds whenever it can't decide, so the worst case is an extra build, never a missed deploy.
- **Changesets details (07).** Two things need verifying: that a `shared`-only changeset bumps consumers with `workspace:^` (fallback: list the consumers in the changeset), and that `changeset publish` tags private packages. The Version Packages PR needs a PAT/App token (`CHANGESETS_TOKEN`), because PRs opened with `GITHUB_TOKEN` don't trigger CI. Releasing is no longer automatic: a forgotten changeset means the change waits for the next release (mitigated by the CI warning).
- **ghcr package access (09).** The existing `orfarchiv-db`, `orfarchiv-relay` and `orfarchiv-scraper` packages belong to their old repos. Pushes from the monorepo fail until the package settings grant `orfarchiv` write access.
- **Freeze window (01 → 10).** Until story 10, Vercel still deploys from the old `orfarchiv-ui` repo, so production hotfixes go there and must be ported with `port-branch.sh`. Keep the window short.
- **`www.orfarchiv.news` must keep working** (user decision). How it behaves today (redirect or its own copy of the app) is recorded in story 01 and checked again in stories 10 and 11. If it serves the app itself, its origin must be added to the relay's `RELAY_ALLOWED_ORIGINS`, or sync fails there.
- **ui v5 release (01).** Installed v4 PWAs talk to the v5 API until they update, and the article content API changed. Production also needs env vars that v4 didn't use. Story 01 checks both and has a rollback to v4.15.1.
- **Relay origin allow-list (10).** The relay accepts preview origins by the Vercel project's hostname pattern. Keeping the existing project keeps the pattern valid; renaming it would break sync on previews and the sync e2e tests.
- **Epic 0005** (planned) is built after this epic (user decision), and its plan must be adjusted first, because it assumes separate repos: `feat/mcp-server` is branched in the root repo instead of the `ui` submodule, `npm` commands become `pnpm --filter ui …`, the release is a changeset instead of a `5.0.0-next.N` prerelease, and the submodule bump goes away. This is a follow-up and isn't changed here.

## Assumptions

- History is kept (user decision). Branch model: `develop` (default) + `main` (user decision). Versioning with changesets and no more ui `next` prereleases (user decision). Vercel stays the UI host (user decision). `relay` is part of the monorepo (user decision).
- ui v5 is released to production on Vercel before the import (user decision, story 01), so the monorepo starts with `main` == `develop`.
- Image names and tags for db/relay/scraper stay `ghcr.io/robin-w151/orfarchiv-<pkg>:<version>` / `latest`, so the hand-managed VPS compose file doesn't change.
- Node stays at 24.x. pnpm is pinned via `packageManager` (current stable major at implementation time).
- Aikido safe-chain supports pnpm (`aikido-pnpm`). TODO: verify in story 03; otherwise use plain pnpm with its `minimumReleaseAge` setting as the supply-chain guard.

## Definition of done

- All stories done, including the final human checkpoint ([11 Final review and test](11-final-review-and-test.md)) passed and signed off by the user.
- Goals G1–G4 verified, with at least one production release of ui and one of db, relay or scraper made from the monorepo.
- The old repos are archived. Root `.claude/CLAUDE.md` no longer mentions submodules.

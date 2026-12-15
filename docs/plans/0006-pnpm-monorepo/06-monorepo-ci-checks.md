# 06: Monorepo CI checks

**Epic:** [0006 pnpm monorepo](README.md)
**Owner:** Claude
**Status:** Todo
**Depends on:** 04
**Size:** M — merges five existing workflows into one with path filtering; patterns all exist already

## User story

As a developer, I want one CI workflow in the root repo that checks only what my PR touches, so that PRs stay fast and a change in `shared` is checked against all consumers.

## Description

Create `.github/workflows/ci.yaml` (triggers: `pull_request` and `push` to `develop` and `main`; `permissions: contents: read`; concurrency per ref with cancel-in-progress for PRs):

- **`changes`** job: a path filter (`dorny/paths-filter`, pinned by SHA like the existing actions) with the outputs `db`, `relay`, `scraper`, `shared`, `ui`, `workflows`. Any change to `shared/**`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, root `package.json` or `.github/workflows/**` marks every package as changed.
- **Setup** (composite action `.github/actions/setup/action.yml`, reused by all jobs): checkout (`persist-credentials: false`), `pnpm/action-setup` (version from `packageManager`), `actions/setup-node` with `node-version-file: package.json` and `cache: pnpm`, safe-chain for pnpm if supported (see story 03), then `pnpm install --frozen-lockfile`.
- **`shared`**: `pnpm --filter @orfarchiv/shared lint && … test`.
- **`db`**: lint + test.
- **`relay`**: lint + test.
- **`scraper`**: lint + unit tests, then the integration tests with a `services: mongodb` container (image `mongo`, port 27017) and `./test.sh` with `ORFARCHIV_DB_URL(S)`, as in today's `scraper/.github/workflows/ci.yaml`.
- **`ui`**: `lint`, `check`, `test:unit`, and the CSP hash verification (`generate:csp-script-hashes`, then fail if `git status --porcelain` isn't empty).
- **`storybook`** (PRs only, when ui changed): build, Playwright Chromium, serve `storybook-static`, `storybook:smoke`. Same steps as `ui/.github/workflows/ci.yaml`.
- **`docker`** (PRs only): `docker build` (no push) for each changed package's image, amd64 only, with GHA cache. This catches Dockerfile breakage before release.
- **`ci-ok`**: `needs` all jobs above, `if: always()`. It fails if any needed job failed or was cancelled, and passes if they were skipped. This is the only required status check (story 09).

Also:

- `.github/workflows/storybook.yaml`: on push to `develop` when ui changed, build + smoke test + deploy to GitHub Pages (moved from ui). The Pages URL becomes `https://robin-w151.github.io/orfarchiv/`. Update the Storybook link in `ui/README.md`.
- `.github/dependabot.yml`: one `npm` entry for directory `/` (Dependabot supports pnpm workspaces from the root lockfile), `target-branch: develop`, monthly, cooldown 2 days, group `dependencies`, `commit-message.prefix: chore(deps)`. Merge the `ignore` lists of the five old configs (no major updates, `@mozilla/readability > 0.5.0`, `@katama-labs/vite-pwa-sveltekit`, …). Add a `github-actions` entry with the same schedule.
- **`changeset`** job (PRs into `develop`, not from `changeset-release/*` branches): run `pnpm changeset status --since=origin/develop`. If `db/`, `relay/`, `scraper/`, `shared/` or `ui/` changed outside tests, stories and docs but no changeset covers the package, write a `::warning::` annotation ("no changeset — this change won't be released") and a job summary. The job **doesn't fail** and isn't part of `ci-ok`, because chore PRs legitimately have no changeset. It needs `fetch-depth: 0`. The `@changesets/cli` dependency is added in story 07; until then the job is skipped.
- `.github/workflows/test.yaml`: moved from `ui/.github/workflows/test.yaml`. It runs Playwright on `deployment_status` events from Vercel (and `workflow_dispatch` with a URL). Steps get `working-directory: ui` and use the shared setup action instead of `npm ci`. Keep `TEST_SYNC_REQUIRED: 'true'`, so the bookmark sync tests fail instead of being skipped when the relay isn't reachable. It runs only for successful deployments of the ui Vercel project (check `github.event.deployment.environment` contains `Preview` or `Production`), so other deployment events are ignored.
- Remove the root's "bump submodules" automation, if there is any outside the sub-repos (none found in the root `.github/`, which doesn't exist yet).

## Acceptance criteria

- [ ] Given a PR that changes only `db/src`, then only `changes`, `db`, `docker` (db) and `ci-ok` run, and `ci-ok` passes.
- [ ] Given a PR that changes `shared/src`, then the db, relay, scraper, ui, shared and storybook jobs all run.
- [ ] Given a PR with an out-of-date `ui/csp-script-hashes.js`, then the `ui` job fails with the existing hint message.
- [ ] Given a failing scraper integration test, then `ci-ok` fails.
- [ ] Given a PR that only touches `docs/`, then `ci-ok` passes with every package job skipped.
- [ ] Given a push to `develop` that changes `ui/`, then Storybook is deployed to `https://robin-w151.github.io/orfarchiv/` (verifiable once Pages is enabled in story 09).
- [ ] Given `test.yaml` dispatched with `URL=https://orfarchiv.news`, then the Playwright suite runs from `ui/` and passes.
- [ ] All third-party actions are pinned by commit SHA with a version comment, like the existing workflows.
- [ ] `actionlint` reports no errors on the new workflows.

## Technical notes

- Source workflows: `db/.github/workflows/ci.yaml`, `relay/.github/workflows/ci.yaml`, `scraper/.github/workflows/ci.yaml`, `shared/.github/workflows/ci.yaml`, `ui/.github/workflows/{ci,storybook}.yaml` (in git history after story 02 deleted them).
- `test.yaml` is moved, not rewritten. Vercel creates the GitHub deployments that trigger it only once the project is connected to this repo (story 10).
- Branch filters: `develop` and `main`. Until story 09 creates `develop`, run the workflows on PRs to verify them.

## Testing

- Open draft PRs from scratch branches with changes in a single package, then in `shared`, then only in docs, and check which jobs run.
- `actionlint` locally.

## Out of scope

- Releases and image publishing (story 07). Vercel build settings (story 08).

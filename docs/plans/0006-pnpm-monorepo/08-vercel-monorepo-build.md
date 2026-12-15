# 08: Vercel build from the monorepo

**Epic:** [0006 pnpm monorepo](README.md)
**Owner:** Claude
**Status:** Todo
**Depends on:** 03
**Size:** M — small code changes, but Vercel's monorepo handling (root directory, pnpm version, files outside `ui/`, ignored build step on shallow clones) can only be partly verified before story 10

## User story

As the maintainer, I want the ui to build and deploy on Vercel from the monorepo, with the same rules for when production and develop are rebuilt, so that hosting keeps working unchanged after the repo merge.

## Description

Vercel stays the host. Today the Vercel project builds the `orfarchiv-ui` repo from its root with npm. After story 10 it builds `Robin-w151/orfarchiv` with **Root Directory `ui`**. That needs:

**1. Install and build in the workspace**

- `ui/vercel.json` gets `"installCommand": "pnpm install --frozen-lockfile"` and keeps `"buildCommand"` default (`pnpm run build` inside `ui/`). Vercel runs the install command from the Root Directory, and pnpm finds the workspace root (`pnpm-workspace.yaml`) one level up. It installs the whole workspace, including `@orfarchiv/shared`. Verify this with `vercel build` locally (see Testing). If it doesn't work, use `"installCommand": "cd .. && pnpm install --frozen-lockfile --filter ui..."`.
- The pnpm version must match `packageManager` in the root `package.json`. Vercel uses it when the project env var `ENABLE_EXPERIMENTAL_COREPACK=1` is set (story 10 sets it). Document this in `ui/README.md`.
- `@orfarchiv/shared` lives outside `ui/`. The Vercel setting "Include files outside the Root Directory in the Build Step" must be on (default for new projects, checked in story 10).
- Keep everything else in `ui/vercel.json` (security headers, `/api/vitals` rewrite) unchanged. The env vars in the Vercel project (e.g. `PUBLIC_SYNC_RELAY_URL`, `PUBLIC_SYNC_STUN_URL`) stay as they are.

**2. Ignored build step**

Replace `ui/scripts/trigger-new-build.js` (exit 0 = skip, exit 1 = build) with `ui/scripts/vercel-ignore-build.js`. With changesets, there are no `chore(release):` commits anymore (story 07), so the rules become:

| Branch (`VERCEL_GIT_COMMIT_REF`) | Build when |
|---|---|
| `main` | `ui/package.json` `version` differs between `HEAD^1` and `HEAD`, i.e. a ui release was merged |
| `develop` | the pushed commit changed `ui/`, `shared/`, `pnpm-lock.yaml` or `pnpm-workspace.yaml` (`git diff --quiet HEAD^1 HEAD -- …` fails) |
| any other branch (PR previews) | the same path check against the previous commit; Vercel's first build of a new branch always builds |

- For merge commits, compare against the first parent (`HEAD^1`).
- Vercel clones with a shallow depth (currently 10). If `HEAD^1` is missing, **build**, so a doubt never skips a deploy.
- Configure it in `ui/vercel.json` as `"ignoreCommand": "node scripts/vercel-ignore-build.js"` (in the repo, instead of only the dashboard setting).
- The `develop` rule replaces "build only prerelease commits": ui no longer has `next` prereleases, so develop.orfarchiv.news shows every ui/shared change, as PR previews already do.

**3. Version and commit hash**

- `APP_VERSION` comes from `process.env.npm_package_version`, which pnpm sets when running `pnpm run build` in `ui/`. Check that it still shows in Einstellungen → Info.
- `getCommitHash()` in `ui/vite.config.ts`: use `VERCEL_GIT_COMMIT_SHA` (first 7 characters) before falling back to `git rev-parse`. This is more robust in Vercel's shallow clone.

**4. Links**

- `ui/README.md`: the Vercel deployment badge points to `Robin-w151/orfarchiv` deployments. The Tests badge points to the root `test.yaml` (story 06).
- `.claude/CLAUDE.md`/root README: one line that the ui is deployed by Vercel from `ui/` with Root Directory `ui`.

## Acceptance criteria

- [ ] Given a clean clone, when running `npx vercel@latest build` in `ui/` with project settings Root Directory `ui` (via `vercel pull` into a scratch project or a local `.vercel/project.json`), then the build succeeds with adapter-vercel and `@orfarchiv/shared` is bundled.
- [ ] Given `vercel-ignore-build.js` with `VERCEL_GIT_COMMIT_REF=main` and a commit that changes `ui/package.json` version, then it exits 1 (build). With a merge that only changes `db/`, it exits 0 (skip).
- [ ] Given `VERCEL_GIT_COMMIT_REF=develop` and a commit changing only `shared/src/…`, then it exits 1. With a commit changing only `relay/`, `scraper/`, `docs/` or `.github/`, it exits 0.
- [ ] Given a repository where `HEAD^1` doesn't exist (shallow clone of depth 1), then it exits 1.
- [ ] Given a production build, then Einstellungen → Info shows the ui version and (in dev mode) the commit hash from `VERCEL_GIT_COMMIT_SHA`.
- [ ] `ui/scripts/trigger-new-build.js` is deleted, and `git grep trigger-new-build` returns nothing.

## Technical notes

- Files: `ui/vercel.json`, `ui/scripts/vercel-ignore-build.js` (new), `ui/scripts/trigger-new-build.js` (deleted), `ui/vite.config.ts`, `ui/README.md`, `.claude/CLAUDE.md`.
- Unit-test the decision function with Vitest by separating it from the `git`/`process.exit` calls (e.g. `decide({ ref, changedFiles, versionChanged })`), and run the script itself against a temporary git repo in the test.
- Vercel docs: https://vercel.com/docs/monorepos, https://vercel.com/docs/project-configuration#ignorecommand, https://vercel.com/docs/deployments/configure-a-build#corepack.

## Testing

- Unit tests for the ignore logic. A local `vercel build` as in the acceptance criteria (needs a Vercel login; if that isn't possible in the dev environment, the human does it in story 10 step 1, which is noted there).

## Out of scope

- Changing project settings in the Vercel dashboard and connecting the repo (story 10).

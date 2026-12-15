# 10: Connect Vercel to the monorepo and archive

**Epic:** [0006 pnpm monorepo](README.md)
**Owner:** Human
**Status:** Todo
**Depends on:** 09
**Size:** M — a handful of Vercel settings and five archive actions; changing the project's Git repo affects production deploys, but the running deployment is untouched

## User story

As the maintainer, I want the existing Vercel project to deploy from `Robin-w151/orfarchiv`, and the old repos archived, so that production, develop and PR previews come from the monorepo and nobody works in the old repos anymore.

## Description

Changing the Vercel project's Git connection and archiving repos are dashboard actions only the owner can take. The current production deployment keeps serving while the connection changes. Domains and environment variables belong to the project and stay as they are.

### Runbook

#### Prerequisites

- [ ] Story 09 done: monorepo merged, `develop` exists and is the default branch.
- [ ] Owner access to the Vercel project (today connected to `Robin-w151/orfarchiv-ui`) and admin on the GitHub repos.
- [ ] Vercel's GitHub App has access to `Robin-w151/orfarchiv`: `GitHub → Settings → Applications → Installed GitHub Apps → Vercel → Configure → Repository access` → add `orfarchiv`.

#### Steps

1. **Optional dry run of the build**
   If Claude couldn't run `vercel build` in story 08:
   ```sh
   cd <MONOREPO_CLONE>/ui
   npx vercel@latest link        # choose the existing project
   npx vercel@latest pull --environment=preview
   npx vercel@latest build
   ```
   - `<MONOREPO_CLONE>`: a local clone of `Robin-w151/orfarchiv` on `develop`.
   **Expected:** `Build Completed in .vercel/output`. Don't commit `ui/.vercel/`.

2. **Set the project env var for pnpm**
   `Vercel → <project> → Settings → Environment Variables → Add`: key `ENABLE_EXPERIMENTAL_COREPACK`, value `1`, environments Production, Preview, Development.
   Docs: https://vercel.com/docs/deployments/configure-a-build#corepack
   **Expected:** the variable is listed.

3. **Build settings**
   `Settings → Build and Deployment` (called "General" in older UIs):
   - Root Directory: `ui`
   - "Include files outside the Root Directory in the Build Step": **enabled**
   - Framework Preset: SvelteKit (unchanged)
   - Install/Build/Ignored Build Step: leave the overrides **off**, because `ui/vercel.json` defines them (story 08). If the dashboard has old overrides (e.g. an Ignored Build Step pointing to `scripts/trigger-new-build.js`), clear them.
   - Node.js version: 24.x (unchanged)
   **Expected:** saved without warnings.

4. **Switch the Git repository**
   `Settings → Git → Connected Git Repository → Disconnect`, then `Connect Git Repository → GitHub → Robin-w151/orfarchiv`.
   - Production Branch: `main` (`Settings → Environments → Production → Branch Tracking`).
   Docs: https://vercel.com/docs/git#deploying-a-git-repository
   **Expected:** the project shows `Robin-w151/orfarchiv`. Production still serves the last deployment from the old repo.

5. **Keep `develop.orfarchiv.news` on the develop branch**
   Don't rename the Vercel project: the relay on the VPS only accepts preview origins matching `https://orfarchiv-*-robins-projects-bb10f956.vercel.app` (`RELAY_ALLOWED_ORIGINS`).
   `Settings → Domains → develop.orfarchiv.news → Edit → Git Branch: develop`. Check that `orfarchiv.news` and `www.orfarchiv.news` still point to Production (or that `www` still redirects to `orfarchiv.news`, as recorded in story 01 step 3).
   **Expected:** all three domains listed as Valid Configuration.

6. **First deployments**
   Push a small ui change to `develop` (e.g. via a PR with a changeset), and open a PR touching `ui/`.
   **Expected:**
   - The PR gets a Vercel preview comment and a "View deployment" link. `test.yaml` runs Playwright against the preview and passes.
   - After merging to `develop`, Vercel builds `develop`, and https://develop.orfarchiv.news → Einstellungen → Info shows the new commit hash.
   - A commit on `develop` that only touches `db/` or `docs/` shows as "Ignored Build Step" in Vercel.

7. **First production release from the monorepo**
   Merge the Version Packages PR that bumps ui, then merge `develop` → `main`.
   **Expected:** Vercel builds `main` (the ui version changed), production is promoted, https://orfarchiv.news shows the new version, and the GitHub release `ui@<version>` exists (story 07). A `develop` → `main` merge without a ui version change is ignored by Vercel.

8. **Port open hotfixes**
   If anything was merged into the old `orfarchiv-ui` repo during the freeze, port it with `docs/plans/0006-pnpm-monorepo/scripts/port-branch.sh ui <BRANCH>` and merge it into `develop`.

9. **Archive the old repos**
   For each of `orfarchiv-db`, `orfarchiv-relay`, `orfarchiv-scraper`, `orfarchiv-shared`, `orfarchiv-ui`:
   1. Edit `README.md` in the GitHub UI and put at the top: `> **Moved** to [Robin-w151/orfarchiv](https://github.com/Robin-w151/orfarchiv/tree/develop/<pkg>). This repository is archived.` Commit directly to the default branch.
   2. `Settings → General → Danger Zone → Archive this repository`.
   Then remove `orfarchiv-ui` from the Vercel GitHub App's repository access.
   **Expected:** five archived repos with the banner.

#### Verify

```sh
gh api repos/Robin-w151/orfarchiv/deployments --jq '.[0:3][] | .environment + " " + .ref'
for r in db relay scraper shared ui; do gh api repos/Robin-w151/orfarchiv-$r --jq '.name + " archived=" + (.archived|tostring)'; done
curl -sf https://orfarchiv.news >/dev/null && echo prod-ok
curl -sfL https://www.orfarchiv.news >/dev/null && echo www-ok
```
**Expected:** recent `Production`/`Preview` deployments on `orfarchiv`; five `archived=true`; `prod-ok`; `www-ok`.

#### Rollback

- Steps 3–5: reconnect `Robin-w151/orfarchiv-ui` in `Settings → Git`, reset Root Directory to empty, and remove `ENABLE_EXPERIMENTAL_COREPACK`. The running production deployment is never affected. Promote an earlier deployment with `Deployments → <deployment> → Promote to Production` if a bad build went live.
- Step 9: `Settings → Unarchive this repository`.

#### Hand back to Claude

- Links to the first preview, develop and production deployments (or their build logs if they failed).

#### Troubleshooting

- **`ERR_PNPM_LOCKFILE_CONFIG_MISMATCH` or a wrong pnpm version in the build log** → step 2 missing, or `packageManager` isn't set in the root `package.json`.
- **`Cannot find module '@orfarchiv/shared/…'`** → step 3 "Include files outside the Root Directory" is off.
- **Every commit is "Ignored"** → the dashboard still has the old Ignored Build Step override (step 3), or the shallow clone is missing `HEAD^1` and the script doesn't treat that as "build" (bug for story 08).
- **`sync.spec.ts` fails on previews, the relay answers 403** → the preview's hostname doesn't match `RELAY_ALLOWED_ORIGINS` on the VPS. Compare the two and fix the variable in the VPS compose file.
- **`test.yaml` doesn't run on previews** → Vercel's GitHub deployments only arrive once step 4 is done; check `Settings → Git → Deployment Status Events` isn't disabled.

## Acceptance criteria

- [ ] Given a PR touching `ui/`, then Vercel deploys a preview from the monorepo and `test.yaml` passes against it.
- [ ] Given a push to `develop` touching `ui/` or `shared/`, then develop.orfarchiv.news is updated. Given one touching only other packages, then Vercel skips the build.
- [ ] Given a ui release merged to `main`, then production is deployed with the new version.
- [ ] Given `www.orfarchiv.news`, then it behaves as recorded in story 01.
- [ ] Given the five old repos, then they are archived with a "Moved" note, and Vercel no longer has access to `orfarchiv-ui`.

## Technical notes

- Repo files that depend on these settings: `ui/vercel.json` (`installCommand`, `ignoreCommand`), `ui/scripts/vercel-ignore-build.js`, root `package.json` (`packageManager`), `.github/workflows/test.yaml`.

## Out of scope

- Changing domains, env vars (other than `ENABLE_EXPERIMENTAL_COREPACK`) or the hosting provider.

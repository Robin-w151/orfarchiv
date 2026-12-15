# 01: Freeze the sub-repos

**Epic:** [0006 pnpm monorepo](README.md)
**Owner:** Human
**Status:** Todo
**Depends on:** –
**Size:** S — merge/close a handful of PRs and one ui release; all in the GitHub UI

## User story

As the maintainer, I want the five sub-repos in a known, quiet state, so that the history import (story 02) captures everything and nothing lands in the old repos afterwards.

## Description

Merging open PRs, releasing ui v5 to production and declaring a freeze are decisions and GitHub actions only the maintainer can take. After this story, every sub-repo's `main` is final until it is archived in story 10.

### Runbook

#### Prerequisites

- [ ] Admin on `Robin-w151/orfarchiv-{db,relay,scraper,shared,ui}`
- [ ] `gh` logged in locally (`gh auth status`)

#### Steps

1. **List open PRs and branches**
   ```sh
   for r in db relay scraper shared ui; do echo "== $r"; gh pr list -R Robin-w151/orfarchiv-$r; done
   gh pr list -R Robin-w151/orfarchiv
   ```
   **Expected:** a short list. As of 2026-12-15 only Dependabot PRs are open: `db` (5), `relay` (1), `scraper` (6), `shared` (1) and `ui` (2). `feat/bookmark-device-sync` is merged.

2. **Dependabot PRs: merge or close**
   Merge the ones that are green. Close the rest; Dependabot recreates them in the monorepo (story 06 config).
   **Expected:** no open Dependabot PRs.

3. **Feature branches: leave them**
   There are none today. If you start one before the freeze, don't merge it just for the migration: story 02 ships `port-branch.sh`, which moves such branches into the monorepo with their history. Write down every branch you want to keep:
   ```sh
   for r in db relay scraper shared ui; do echo "== $r"; git -C $r ls-remote --heads origin | grep -v -e main -e develop -e dependabot; done
   ```

4. **Release ui v5 to production (recommended)**
   ui `develop` (v5.0.0-next.25, SvelteKit 3, bookmark device sync) is 162 commits ahead of `main` (v4.15.1). Shipping it now on Vercel separates "new app version" from "new repo":
   `orfarchiv-ui → Pull requests → New → base: main ← compare: develop`, title `chore: release v5`, **Create a merge commit** (not squash, to keep develop and main in line).
   **Expected:** the CI `release` job publishes `v5.0.0`, Vercel deploys production, and https://orfarchiv.news → Einstellungen → Info shows `5.0.0`.
   If you decide **not** to do this now, tell Claude in the handoff: story 02 then imports ui `main` and `develop` separately.

5. **Bump the root submodules to the final SHAs**
   ```sh
   cd <ROOT_CLONE>
   git checkout main && git pull
   git submodule update --remote db relay scraper shared && (cd ui && git fetch && git checkout origin/main)
   git add db relay scraper shared ui && git commit -m "chore: bump submodules" && git push
   ```
   - `<ROOT_CLONE>`: your local checkout of `Robin-w151/orfarchiv`.
   **Expected:** `git submodule status` shows each submodule on its repo's latest `main`.

6. **Start the freeze**
   From now on, don't merge anything into the five old repos. The "moved" notes in their READMEs come with the archive in story 10.

#### Verify

```sh
for r in db relay scraper shared ui; do echo "$r $(git ls-remote https://github.com/Robin-w151/orfarchiv-$r.git refs/heads/main | cut -c1-8)"; done
git -C ui rev-list --count origin/main..origin/develop   # 0 if step 4 was done
```
**Expected:** the SHAs match `git submodule status` in the root; ui develop is not ahead of main.

#### Rollback

Nothing to roll back except the ui release. If v5 misbehaves in production, revert on Vercel (`Deployments → <previous> → Promote to Production`) and fix it forward on `develop`.

#### Hand back to Claude

- The list of branches to port later (step 3).
- Whether ui v5 was released to `main` (step 4).

#### Troubleshooting

- **The release job doesn't publish after merging develop into main** → semantic-release saw no `feat`/`fix` commits newer than the last tag on `main`. Check the job log for "There are no relevant changes".

## Acceptance criteria

- [ ] Given the five sub-repos, when listing open PRs, then no Dependabot PRs are open.
- [ ] Given the root repo, when running `git submodule status`, then each submodule points to its repo's current `main`.
- [ ] Given ui, when comparing branches, then `develop` has no commits that `main` lacks (or the decision not to release is recorded).
- [ ] The branches to keep are written down and handed to Claude.

## Technical notes

- Freeze period: from this story until story 10 connects Vercel to the monorepo and archives the repos. Keep it short. Until then, production hotfixes still go through the old `orfarchiv-ui` repo (Vercel still deploys from it), and they must be ported with `port-branch.sh` afterwards.

## Out of scope

- Moving the feature branches (story 02 provides the script, story 09 runs it).

# 01: Release ui v5 and freeze the sub-repos

**Epic:** [0006 pnpm monorepo](README.md)
**Owner:** Human
**Status:** Todo
**Depends on:** –
**Size:** M — a production release of 162 commits with a breaking API change and new env vars, then a few GitHub actions for the freeze; rollback is one click on Vercel

## User story

As the maintainer, I want ui v5 live in production and the five sub-repos in a known, quiet state, so that the history import (story 02) starts from `main` == `develop`, and problems with the new app version aren't mixed up with problems from the migration.

## Description

Releasing to production, checking env vars on Vercel, merging PRs and declaring a freeze can only be done by the maintainer. Part A releases ui v5 with the existing flow (semantic-release + Vercel). Part B freezes the old repos. After this story, every sub-repo's `main` is final until it is archived in story 10.

What v5 brings compared to v4.15.1: semantic search with content embeddings, several DB targets with failover, bookmark device sync, search match modes, audio chapters, color scheme toggle in the header, new AI models, and the moves to SvelteKit 3 and Effect 4. The breaking change is the article content API, which now returns `contentHtml` and `contentChapters` instead of `content` and `contentText`.

### Runbook

#### Prerequisites

- [ ] Admin on `Robin-w151/orfarchiv-{db,relay,scraper,shared,ui}`, `gh` logged in (`gh auth status`)
- [ ] Owner access to the Vercel project of the ui, SSH access to the VPS
- [ ] Desktop browser, and a phone with the ORF Archiv PWA installed **from production (v4) and opened at least once before the release**
- [ ] A second device for bookmark sync

#### Part A: release ui v5

1. **Check that develop is ready**
   ```sh
   gh run list -R Robin-w151/orfarchiv-ui --branch develop -L 5
   gh release view v5.0.0-next.25 -R Robin-w151/orfarchiv-ui
   curl -s https://relay.orfarchiv.news/health
   ```
   **Expected:** the latest `CI` and `Test` runs on `develop` are green, and the relay answers `"status":"ok"`. Don't merge the two open ui Dependabot PRs before the release: their CI fails (2026-12-14), and new dependencies would change what was tested on develop.

2. **Check the Production env vars**
   `Vercel → <project> → Settings → Environment Variables`, filter by **Production**. These have been tested on Preview/develop, but v4 doesn't use most of them, so they may be missing or scoped to Preview only:

   | Variable | Value for Production |
   |---|---|
   | `ORFARCHIV_DB_URLS` | VPS first, Atlas M0 second, separated by `;` (see [epic 0001 story 11](../0001-self-hosted-db/11-point-ui-reads-at-vps.md)) |
   | `ORFARCHIV_DB_URL` | **Keep it.** v4 reads this one, so a rollback needs it |
   | `ORFARCHIV_EMBEDDING_URL`, `ORFARCHIV_EMBEDDING_TOKEN` | same as Preview |
   | `ORFARCHIV_SEMANTIC_CONTENT_ENABLED` | `true`, as on develop |
   | `ORFARCHIV_CONTENT_EMBEDDING_EXCLUDED_TARGETS` | the Atlas M0 label `<cluster>.mongodb.net` (required when the previous one is `true`) |
   | `PUBLIC_SYNC_RELAY_URL` | `wss://relay.orfarchiv.news/ws` |
   | `PUBLIC_SYNC_STUN_URL` | `stun:relay.orfarchiv.news:3478` |
   | `PUBLIC_APP_MODE` | `prod` |
   | `PUBLIC_ENABLE_ANALYTICS` | unchanged (`true` or `false`, v5 rejects anything else) |

   `ORFARCHIV_EMBEDDING_RATE_LIMIT` and `ORFARCHIV_EMBEDDING_RATE_WINDOW` are optional; copy them if Preview sets them.
   **Expected:** every variable is listed for Production. Changes apply to the next deployment, so the running v4 isn't affected.

3. **Record how `www` behaves today**
   `www.orfarchiv.news` must keep working through the release and the migration.
   ```sh
   curl -sI https://www.orfarchiv.news | grep -i -e '^HTTP' -e '^location'
   curl -sI http://www.orfarchiv.news | grep -i -e '^HTTP' -e '^location'
   ```
   Write down the result for stories 10 and 11. Then:
   - **3xx to `https://orfarchiv.news/`:** nothing to do.
   - **200 (serves the app itself):** bookmark sync would fail there, because the relay refuses unknown origins. On the VPS, add `https://www.orfarchiv.news` to `RELAY_ALLOWED_ORIGINS` of `orfarchiv-relay` in `<compose-dir>` and run `docker compose up -d orfarchiv-relay`. Don't add a redirect instead: bookmarks are stored per origin, so users of `www` would lose sight of theirs.
   - **Error:** www doesn't work today. Add it under `Vercel → Settings → Domains` as a redirect to `orfarchiv.news`, with the DNS record Vercel shows.
   - `<compose-dir>`: the directory of the VPS compose file, as in epic 0001.

4. **Note the rollback target**
   `Vercel → Deployments`, filter by Production. Copy the URL of the current v4.15.1 deployment.
   **Expected:** you can open it and see 4.15.1 under Einstellungen → Info.

5. **Open and merge the release PR**
   ```sh
   gh pr create -R Robin-w151/orfarchiv-ui --base main --head develop --title "Release 5.0.0" --body ""
   gh pr checks <PR> -R Robin-w151/orfarchiv-ui --watch
   gh pr merge <PR> -R Robin-w151/orfarchiv-ui --merge
   ```
   - `<PR>`: the number printed by the first command.
   - `--merge` creates a merge commit, as in earlier releases. Don't squash: semantic-release needs the single commits, and `main` and `develop` must share history.

   **Expected:** the CI `release` job on `main` pushes `chore(release): 5.0.0 [skip ci]` and publishes release `v5.0.0`. Vercel skips the merge commit and builds the release commit.

6. **Wait for production**
   ```sh
   gh release view v5.0.0 -R Robin-w151/orfarchiv-ui
   gh run list -R Robin-w151/orfarchiv-ui --workflow test.yaml -L 3
   ```
   **Expected:** the release exists, and the `Test` run for the production deployment is green. It includes the sync specs, which fail if `PUBLIC_SYNC_RELAY_URL` is missing.

7. **Test production by hand**

   | # | Steps | Expected | Result |
   |---|-------|----------|--------|
   | R1 | https://orfarchiv.news → Einstellungen → Info | Version 5.0.0 | |
   | R2 | News list, "load more", keyword search with each match mode | Results as on develop | |
   | R3 | Semantic search for a topic that only appears in article text | Relevant stories; no error in the Vercel function logs | |
   | R4 | Open an article, start audio mode | Content with images and tables; chapters are shown | |
   | R5 | Phone with the v4 PWA: open it, open an article, then close and reopen the app | It updates to 5.0.0. At most one article load fails before the update (old client, new API) | |
   | R6 | Same phone: bookmarks and settings | All bookmarks from v4 are still there; sources and appearance unchanged | |
   | R7 | Pair two devices under Synchronisierung and pull bookmarks | Bookmarks arrive | |
   | R8 | `curl -sI https://orfarchiv.news/settings \| grep -i permissions-policy` | Contains `camera=(self)` | |
   | R9 | Open https://www.orfarchiv.news | Same behavior as in step 3; if it serves the app, R7 works there too | |

8. **Bring the release commit back to develop**
   ```sh
   cd <ROOT_CLONE>/ui
   git fetch origin && git checkout develop && git pull --ff-only
   git merge --ff-only origin/main && git push origin develop
   ```
   - `<ROOT_CLONE>`: your local checkout of `Robin-w151/orfarchiv`.

   **Expected:** a fast-forward. `main` and `develop` point to the same commit, and develop.orfarchiv.news shows 5.0.0.

9. **Let it run for a few days**
   Watch the Vercel function logs for `SearchError` and `Database target '…' failed`, and the VPS load. Fix bugs on `develop` and release them as `5.0.x` the same way (steps 5, 6 and 8).
   **Expected:** no new recurring errors. Start part B only when you're happy with v5.

#### Part B: freeze the sub-repos

10. **List open PRs and branches**
    ```sh
    for r in db relay scraper shared ui; do echo "== $r"; gh pr list -R Robin-w151/orfarchiv-$r; done
    gh pr list -R Robin-w151/orfarchiv
    ```
    **Expected:** a short list. As of 2026-12-15 only Dependabot PRs are open: `db` (5), `relay` (1), `scraper` (6), `shared` (1) and `ui` (2).

11. **Dependabot PRs: merge or close**
    Merge the ones that are green, except in `ui`, where you close them so that production stays as tested. Close the rest; Dependabot recreates them in the monorepo (story 06 config).
    **Expected:** no open Dependabot PRs.

12. **Feature branches: leave them**
    There are none today. If you start one before the freeze, don't merge it just for the migration: story 02 ships `port-branch.sh`, which moves such branches into the monorepo with their history. Write down every branch you want to keep:
    ```sh
    for r in db relay scraper shared ui; do echo "== $r"; git -C $r ls-remote --heads origin | grep -v -e main -e develop -e dependabot; done
    ```

13. **Bump the root submodules to the final SHAs**
    ```sh
    cd <ROOT_CLONE>
    git checkout main && git pull
    git submodule update --remote db relay scraper shared && (cd ui && git fetch && git checkout origin/main)
    git add db relay scraper shared ui && git commit -m "chore: bump submodules" && git push
    ```
    **Expected:** `git submodule status` shows each submodule on its repo's latest `main`.

14. **Start the freeze**
    From now on, don't merge anything into the five old repos. The "moved" notes in their READMEs come with the archive in story 10.

#### Verify

```sh
for r in db relay scraper shared ui; do echo "$r $(git ls-remote https://github.com/Robin-w151/orfarchiv-$r.git refs/heads/main | cut -c1-8)"; done
git -C ui fetch origin && git -C ui rev-parse origin/main origin/develop   # two identical SHAs
```
**Expected:** the SHAs match `git submodule status` in the root, and ui `main` and `develop` are identical.

#### Rollback

- **v5 misbehaves in production:** `Vercel → Deployments → <v4.15.1 deployment from step 4> → Promote to Production`. v5 doesn't change the bookmark storage, so local data keeps working. Vercel stops assigning new production deployments automatically after a rollback; undo that by promoting the fixed release.
- **Only sync misbehaves:** remove `PUBLIC_SYNC_RELAY_URL` for Production and redeploy. The section is then hidden.
- **Only fused search misbehaves:** set `ORFARCHIV_SEMANTIC_CONTENT_ENABLED` to `false` for Production and redeploy. Search falls back to titles.
- Keep the git release `v5.0.0` in every case and fix forward with `5.0.1`.

#### Hand back to Claude

- The results of R1–R9, and the `www` result from step 3.
- The list of branches to port later (step 12).

#### Troubleshooting

- **The release job publishes nothing** → check its log. "There are no relevant changes" means that the PR was squashed. A different version than 5.0.0 means that the commit with the `BREAKING CHANGE` footer (`1b70c4c`) isn't part of the merge.
- **v5.0.0 is released but Vercel doesn't build** → `scripts/trigger-new-build.js` only builds `chore(release):` commits. Check that the release commit is the tip of `main`, then redeploy it from the dashboard.
- **The Vercel build fails with an env validation error** → a variable from step 2 is missing or has an invalid value.
- **Semantic search returns an error or only title matches** → `ORFARCHIV_EMBEDDING_*` or `ORFARCHIV_SEMANTIC_CONTENT_ENABLED` is missing for Production.
- **Sync shows no devices on one domain** → that origin isn't in `RELAY_ALLOWED_ORIGINS` (step 3).

## Acceptance criteria

- [ ] Given https://orfarchiv.news, when opening Einstellungen → Info, then it shows version 5.0.0 or a later 5.0.x, and R1–R9 pass.
- [ ] Given a phone with the v4 PWA, when it is updated to v5, then all bookmarks and settings are kept.
- [ ] Given `www.orfarchiv.news`, when opening it, then the app is reachable (directly or by redirect), and the behavior is written down.
- [ ] Given ui, when comparing branches, then `main` and `develop` point to the same commit.
- [ ] Given the five sub-repos, when listing open PRs, then no Dependabot PRs are open.
- [ ] Given the root repo, when running `git submodule status`, then each submodule points to its repo's current `main`.
- [ ] The branches to keep are written down and handed to Claude.

## Technical notes

- Release flow: `ui/.releaserc.json`, the `release` job in `ui/.github/workflows/ci.yaml`, `ui/scripts/trigger-new-build.js`. The env variables are defined in `ui/src/env.ts`.
- This also completes the production release that [epic 0004 story 12](../0004-bookmark-device-sync/12-device-qa-release.md) deferred.
- Freeze period: from step 14 until story 10 connects Vercel to the monorepo and archives the repos. Keep it short. Until then, production hotfixes still go through the old `orfarchiv-ui` repo (Vercel still deploys from it), and they must be ported with `port-branch.sh` afterwards.

## Out of scope

- Moving the feature branches (story 02 provides the script, story 09 runs it).
- New features for v5. Only fixes are released after 5.0.0 and before the freeze.

# 15: Final review and test

**Epic:** [0006 pnpm monorepo and self-hosted UI](README.md)
**Owner:** Human
**Status:** Todo
**Depends on:** 14
**Size:** M — four packages, CI/release/deploy pipelines, three environments and a PWA to check

## User story

As the owner of this project, I want to review and test all changes of epic 0006 before it is marked done, so that nothing ships that I haven't seen working.

## Description

Final gate of the epic: review the code changes of all stories, then test the whole feature end to end against the epic goals and every story's acceptance criteria.

### Runbook

#### Prerequisites

- [ ] All other stories of this epic are Done.
- [ ] Code: everything since the root `main` commit before the merge in story 12 (`<PRE_MERGE_SHA>` = first parent of the merge commit), plus later fix PRs.
- [ ] Tools: Node 24, pnpm (version from root `package.json`), Docker, `gh`, `shellcheck`.
- [ ] Devices: desktop Chrome + Firefox, your phone with the installed PWA.

#### 1. Review the changes

```sh
git fetch origin
git diff <PRE_MERGE_SHA>...origin/develop --stat -- . ':!*/CHANGELOG.md' | tail -5
git diff <PRE_MERGE_SHA>...origin/develop -- package.json pnpm-workspace.yaml .npmrc .github deploy .husky .devcontainer .vscode .claude
```

| Story | Main files changed | Look closely at |
|-------|--------------------|-----------------|
| 02 Import histories | history, `docs/plans/0006-…/scripts/*.sh` | No gitlinks or `.gitmodules` left. Tags prefixed. Spot-check `git log -- ui/` and `git blame` |
| 03 pnpm workspace | root `package.json`, `pnpm-workspace.yaml`, `shared/package.json`, 30 `@orfarchiv/shared/*` imports, `db/tsconfig.json` | `overrides` complete; build-script allow-list minimal; no `shamefully-hoist` |
| 04 Root tooling | `.husky/`, `commitlint.config.js`, `.devcontainer/*`, `.vscode/*`, `.claude/CLAUDE.md`, READMEs | Hook only runs ui checks for ui/shared changes |
| 05 Docker images | `{db,scraper,ui}/Dockerfile`, `.dockerignore` | No devDeps or `.env` in runtime images; non-root user; build args |
| 06 CI | `.github/workflows/ci.yaml`, `storybook.yaml`, `.github/actions/setup`, `dependabot.yml` | Path filters (shared → all); `ci-ok` logic for skipped jobs; actions pinned by SHA |
| 07 Releases | `.changeset/config.json`, `release.yaml`, `images.yaml`, `Info.svelte`, root README "Releasing" | `privatePackages`, `baseBranch: develop`, `CHANGESETS_TOKEN` use, shared → consumer bumps, no image for shared |
| 08 Remove Vercel | `ui/vite.config.ts`, `ui/src/hooks.server.ts`, `ui/src/env.ts`, `AppLayout.svelte`, deleted `vercel.json`/scripts | Header values identical to the old `vercel.json`; no leftover `PUBLIC_ENABLE_ANALYTICS` |
| 09 Deploy tooling | `deploy/vps/**`, `deploy.yaml`, `develop.yaml`, `e2e.yaml` | **Security:** argument validation in `orfarchiv-deploy`, quoting, lock, rollback path; nginx `X-Real-IP`, cache key, HSTS |
| 10 Previews | script `preview` commands, `nginx/sites-available/preview.orfarchiv.news`, `preview.yaml` | Fork guard; container limits; image cleanup permissions |

#### 2. Set up a test environment

1. **Fresh clone and install**
   ```sh
   git clone https://github.com/Robin-w151/orfarchiv.git /tmp/orfarchiv-review && cd /tmp/orfarchiv-review
   pnpm install --frozen-lockfile
   ```
   **Expected:** no submodule prompts, install succeeds.
2. **Local DB** (devcontainer, or):
   ```sh
   docker compose -f db/docker-compose.yml up -d orfarchiv-db-1
   ```
3. **Start the UI**
   ```sh
   pnpm dev
   ```
   **Expected:** http://localhost:3001 shows the news list (with data if your local DB is seeded).

#### 3. Run automated checks

```sh
pnpm lint
pnpm check
pnpm test
pnpm build
shellcheck deploy/vps/orfarchiv-deploy
docker build -f ui/Dockerfile -t orfarchiv-ui:review .
```
**Expected:** all green, no new warnings. In GitHub Actions: the last `ci.yaml`, `release.yaml`, `develop.yaml`, `preview.yaml` and `deploy.yaml` runs are green.

#### 4. Manual test cases

| # | Covers | Steps | Expected | Result |
|---|--------|-------|----------|--------|
| T1 | G1, 02 | `git log --oneline -- scraper/ \| wc -l`; `git tag -l 'scraper@*' \| wc -l`; `git ls-files -s \| awk '$1==160000'`; open `orfarchiv-ui` on GitHub | ≥ 393; ≥ 170; empty; repo archived with "Moved" note (all four) | |
| T2 | G2, 03 | In `shared/src/targets/targets.ts`, rename an exported function, then run `pnpm lint` (don't commit) | db, scraper and ui all report the broken import in one run | |
| T3 | 04 | `git commit --allow-empty -m "foo"` | commitlint rejects it | |
| T4 | G3, 06 | Open a PR that only changes `db/README.md`; then one that changes `db/src` without a changeset | Only the db-related jobs + `ci-ok` run; `ci-ok` green. The second PR shows the "no changeset" warning without failing | |
| T5 | G3, 07 | Merge a db fix with a `db: patch` changeset into develop; merge the Version Packages PR; merge develop → main | Version PR has a verified commit and `ci-ok`; then `db@<next>` tag, GitHub release with changelog, `orfarchiv-db:<next>` + `latest` for amd64/arm64; scraper and ui not released | |
| T6 | G3, 07 | Add a changeset bumping only `@orfarchiv/shared`, check the Version Packages PR (don't merge) | db, scraper and ui get patch bumps too (or the documented fallback rule applies) | |
| T7 | G4, 09 | Push to develop touching `ui/` | `develop.yaml` builds, deploys, e2e green; develop.orfarchiv.news Info shows the new hash | |
| T8 | G4, 07, 09 | Merge develop → main after a Version Packages PR that bumps ui | ui tagged and released on main and deployed to production by CI; Info shows the new version linked to the `ui@<version>` release | |
| T9 | G4, 09 | On the VPS: `orfarchiv-deploy rollback prod`, then redeploy the current version | Previous version served within ~1 minute, then the current one again | |
| T10 | 09 | Deploy a tag that doesn't exist / an image that fails its health check (e.g. `deploy develop` with a broken env in a copy) | Script exits non-zero and the old version keeps serving | |
| T11 | 09 | `ssh -i <ci-key> orfarchiv-deploy@<vps> 'deploy prod 1.0.0; id'` | Usage text, exit 2, nothing deployed | |
| T12 | G5, 10 | Open a same-repo PR touching `ui/` | Preview at `pr-<N>.preview.orfarchiv.news` with the change, `X-Robots-Tag` set, e2e check green | |
| T13 | G5, 10 | Push a second commit to the PR, then close it | Preview updates; after closing, the container and `pr-<N>-*` images are gone | |
| T14 | 10 | `curl -sI https://pr-07.preview.orfarchiv.news` and a closed PR's URL | 404 and 503 | |
| T15 | G6, 08 | `curl -sI https://orfarchiv.news/` and `/settings` | Referrer-Policy, X-Content-Type-Options, X-Frame-Options, X-XSS-Protection, Permissions-Policy (same values as the old vercel.json), CSP, HSTS; no `x-vercel-*` | |
| T16 | 08, 09 | Repeat a semantic search quickly from two different networks (phone on mobile data + laptop) until rate-limited on one | Only the device that hit the limit is limited | |
| T17 | 09 | Request the same `news.search` URL twice | `X-Cache-Status: MISS`, then `HIT` | |
| T18 | Regression | On https://orfarchiv.news: list loads, keyword search, semantic search, article content view, sources settings, bookmarks, dark mode, offline reload (PWA) | All work as before the migration | |
| T19 | Regression | Installed PWA on the phone: open, refresh, bookmarks | Works; existing bookmarks intact | |
| T20 | Regression | Storybook at `https://robin-w151.github.io/orfarchiv/` | Loads, stories render | |
| T21 | Regression | On the VPS: `docker ps` for scraper/db containers; latest scrape timestamp in the UI | Unchanged and current (the scraper still writes) | |
| T22 | G6, 14 | Vercel dashboard; GitHub installed apps | Project deleted; no Vercel access to the repos | |

#### 5. Outcome

- **Pass:** set this story and the epic's Status to Done, and update the story table. Create follow-up notes for epics 0004/0005 (Vercel references) and the optional `db1` port hardening.
- **Fail:** write each problem under Findings below (test #, what happened, expected). Hand back to Claude, who turns findings into fix stories before this checkpoint (or a follow-up epic); then repeat this story.

#### Troubleshooting

- **`pnpm install` fails with ignored build scripts** → a new dependency needs an install script. Add it to the allow-list in `pnpm-workspace.yaml` (story 03).
- **Production shows an old version after a release** → check the `deploy.yaml` run: skipped means `DEPLOY_ENABLED` isn't `true`; failed means look at the health-check output.
- **T16 limits both devices** → nginx doesn't send `X-Real-IP` or `ADDRESS_HEADER` is missing (story 13 troubleshooting).

## Findings

- (filled in by the user during review and testing)

## Acceptance criteria

- [ ] Code changes of all stories reviewed; no open concerns (or concerns recorded as findings).
- [ ] Automated checks pass.
- [ ] Every manual test case passes, covering every epic goal and every story's acceptance criteria.
- [ ] User signs off; epic Status set to Done.

## Out of scope

- Fixing problems found here — they become new stories.

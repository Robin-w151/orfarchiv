# 11: Final review and test

**Epic:** [0006 pnpm monorepo](README.md)
**Owner:** Human
**Status:** Todo
**Depends on:** 10
**Size:** M — five packages, CI, releases, Vercel builds for three environments, and regression of the live app

## User story

As the owner of this project, I want to review and test all changes of epic 0006 before it is marked done, so that nothing ships that I haven't seen working.

## Description

Final gate of the epic: review the code changes of all stories, then test the whole feature end to end against the epic goals and every story's acceptance criteria.

### Runbook

#### Prerequisites

- [ ] All other stories of this epic are Done.
- [ ] Code: everything since the root `main` commit before the merge in story 09 (`<PRE_MERGE_SHA>` = first parent of the merge commit), plus later fix PRs.
- [ ] Tools: Node 24, pnpm (version from root `package.json`), Docker, `gh`.
- [ ] Devices: desktop browser, your phone with the installed PWA.

#### 1. Review the changes

```sh
git fetch origin
git diff <PRE_MERGE_SHA>...origin/develop --stat -- . ':!*/CHANGELOG.md' | tail -5
git diff <PRE_MERGE_SHA>...origin/develop -- package.json pnpm-workspace.yaml .npmrc .changeset .github .husky .devcontainer .vscode .claude ui/vercel.json ui/scripts
```

| Story | Main files changed | Look closely at |
|-------|--------------------|-----------------|
| 02 Import histories | history, `docs/plans/0006-pnpm-monorepo/scripts/*.sh` | No gitlinks or `.gitmodules` left. Tags renamed to `<pkg>@<version>`. Spot-check `git log -- ui/` and `git blame` |
| 03 pnpm workspace | root `package.json`, `pnpm-workspace.yaml`, `shared/package.json`, 38 `@orfarchiv/shared/*` imports, `{db,relay}/tsconfig.json` | `overrides` complete; build-script allow-list minimal; no `shamefully-hoist`; packages `private` |
| 04 Root tooling | `.husky/`, `commitlint.config.js`, `.devcontainer/*`, `.vscode/*`, `.claude/CLAUDE.md`, READMEs | Hook only runs ui checks for ui/shared changes |
| 05 Docker images | `{db,relay,scraper,ui}/Dockerfile`, `.dockerignore` | No devDeps or `.env` in runtime images; non-root user |
| 06 CI | `.github/workflows/{ci,storybook,test}.yaml`, `.github/actions/setup`, `dependabot.yml` | Path filters (shared → all); `ci-ok` logic for skipped jobs; changeset warning; actions pinned by SHA |
| 07 Releases | `.changeset/config.json`, `release.yaml`, `images.yaml`, `Info.svelte`, root README "Releasing" | `privatePackages`, `baseBranch: develop`, `CHANGESETS_TOKEN` use, shared → consumer bumps, images only for db/relay/scraper |
| 08 Vercel build | `ui/vercel.json`, `ui/scripts/vercel-ignore-build.js`, `ui/vite.config.ts` | Ignore rules per branch; "build when unsure" on shallow clones; headers in `vercel.json` unchanged |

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
docker build -f scraper/Dockerfile -t orfarchiv-scraper:review .
docker build -f relay/Dockerfile -t orfarchiv-relay:review .
docker build -f ui/Dockerfile -t orfarchiv-ui:review .
```
**Expected:** all green, no new warnings. In GitHub Actions: the last `ci.yaml`, `release.yaml`, `storybook.yaml` and `test.yaml` runs are green.

#### 4. Manual test cases

| # | Covers | Steps | Expected | Result |
|---|--------|-------|----------|--------|
| T1 | G1, 02, 10 | `git log --oneline -- scraper/ \| wc -l`; `git tag -l 'scraper@*' \| wc -l`; `git ls-files -s \| awk '$1==160000'`; open `orfarchiv-ui` on GitHub | ≥ 393; ≥ 170; empty; repo archived with "Moved" note (all five) | |
| T2 | G2, 03 | In `shared/src/targets/targets.ts`, rename an exported function, then run `pnpm -r --no-bail lint; pnpm check`. Repeat with a constant in `shared/src/relay/relay.constants.ts` (don't commit) | First: db, scraper and ui report the broken import. Second: relay and ui do | |
| T3 | 04 | `git commit --allow-empty -m "foo"` | commitlint rejects it | |
| T4 | G3, 06 | Open a PR that only changes `db/README.md`; then one that changes `db/src` without a changeset | Only the db-related jobs + `ci-ok` run; `ci-ok` green. The second PR shows the "no changeset" warning without failing | |
| T5 | G3, 07 | Merge a db fix with a `db: patch` changeset into develop; merge the Version Packages PR; merge develop → main | Version PR has a verified commit and `ci-ok`; then `db@<next>` tag, GitHub release with changelog, `orfarchiv-db:<next>` + `latest` for amd64/arm64; relay, scraper and ui not released | |
| T6 | G3, 07 | Add a changeset bumping only `@orfarchiv/shared`, check the Version Packages PR (don't merge) | db, relay, scraper and ui get patch bumps too (or the documented fallback rule applies) | |
| T7 | G4, 08, 10 | Open a PR touching `ui/` | Vercel preview from the monorepo; `test.yaml` green against it | |
| T8 | G4, 08 | Push to develop touching `shared/` only; then one touching `scraper/` only | First: develop.orfarchiv.news rebuilt (new hash in Info). Second: "Ignored Build Step" in Vercel | |
| T9 | G4, 07, 08 | Merge develop → main after a Version Packages PR that bumps ui; then a develop → main merge without a ui bump | First: production deployed, Info shows the new version linked to the `ui@<version>` release. Second: Vercel skips the build | |
| T10 | 05 | `docker run --rm orfarchiv-scraper:review --help`; run `orfarchiv-ui:review` with `ORFARCHIV_DB_URL` against the local DB; `docker run --rm -p 8090:8080 orfarchiv-relay:review` and `curl localhost:8090/health` | Help printed; news list loads on the container port; relay reports `"status":"ok"` | |
| T11 | Regression | On https://orfarchiv.news: list loads, keyword search, semantic search, article content view, sources settings, bookmarks, dark mode, offline reload (PWA) | All work as before the migration | |
| T12 | Regression | `curl -sI https://orfarchiv.news/ \| grep -i -e permissions-policy -e x-frame-options -e content-security` | Headers as before (from `ui/vercel.json` and `kit.csp`) | |
| T13 | Regression | Installed PWA on the phone: open, refresh, bookmarks | Works; existing bookmarks intact | |
| T14 | Regression | Storybook at `https://robin-w151.github.io/orfarchiv/` | Loads, stories render | |
| T15 | Regression | Bookmark sync: pair two devices on https://orfarchiv.news and sync a new bookmark | Arrives on the other device | |
| T16 | Regression | On the VPS: db/relay/scraper containers on the latest images (relay is pinned to a version in the compose file, so raise it by hand after its first monorepo release); `curl -s https://relay.orfarchiv.news/health`; latest scrape timestamp in the UI | Relay ok; scrape timestamp current (the scraper still writes) | |
| T17 | G4, 10 | Open https://www.orfarchiv.news and `curl -sI https://www.orfarchiv.news` | The app is reachable and behaves as recorded in story 01 step 3 | |

#### 5. Outcome

- **Pass:** set this story and the epic's Status to Done, and update the story table. Next, adjust the plan of epic 0005 to the monorepo before building it (see the epic's Risks).
- **Fail:** write each problem under Findings below (test #, what happened, expected). Hand back to Claude, who turns findings into fix stories before this checkpoint (or a follow-up epic); then repeat this story.

#### Troubleshooting

- **`pnpm install` fails with ignored build scripts** → a new dependency needs an install script. Add it to the allow-list in `pnpm-workspace.yaml` (story 03).
- **Production shows an old version after a ui release** → check the Vercel deployment for `main`: "Ignored" means `ui/package.json`'s version didn't change in that merge (story 08 rules). Redeploy from the Vercel dashboard and file a finding.

## Findings

- (filled in by the user during review and testing)

## Acceptance criteria

- [ ] Code changes of all stories reviewed; no open concerns (or concerns recorded as findings).
- [ ] Automated checks pass.
- [ ] Every manual test case passes, covering every epic goal and every story's acceptance criteria.
- [ ] User signs off; epic Status set to Done.

## Out of scope

- Fixing problems found here — they become new stories.

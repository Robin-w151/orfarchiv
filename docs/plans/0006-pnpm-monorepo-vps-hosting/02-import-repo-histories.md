# 02: Import repo histories

**Epic:** [0006 pnpm monorepo and self-hosted UI](README.md)
**Owner:** Claude
**Status:** Todo
**Depends on:** 01
**Size:** M — scripted git surgery on four repos; low code volume, but filter-repo details (tags, nested gitlinks) need care

## User story

As the maintainer, I want `db`, `scraper`, `shared` and `ui` as plain folders of the root repo with their full history, so that `git log`/`blame` keep working and submodules disappear.

## Description

Write and run a repeatable import script that produces a branch `chore/monorepo` in the root repo:

1. Start from `origin/main` of the root.
2. Remove the submodules: `git submodule deinit -f --all`, `git rm db scraper shared ui`, delete `.gitmodules`, commit `chore: remove submodules`.
3. For each `<pkg>` in `db scraper shared ui`:
   - fresh `git clone` of `https://github.com/Robin-w151/orfarchiv-<pkg>.git` into a scratch dir (filter-repo requires a fresh clone),
   - `git filter-repo --to-subdirectory-filter <pkg> --tag-rename 'v:<pkg>@' --refs main` (plus `develop` for ui only if story 01 did not release v5),
   - in the root: `git fetch <scratch> main --tags`, `git merge --allow-unrelated-histories --no-ff FETCH_HEAD -m "chore: import <pkg> history"`.
4. Remove the nested `shared` submodules from the imported trees: `git rm --cached db/src/shared/common scraper/src/shared/common ui/src/lib/shared/common`, delete `db/.gitmodules`, `scraper/.gitmodules`, `ui/.gitmodules`, commit `chore: remove nested shared submodules`. The code then fails to resolve `#common/*` until story 03; that is expected on this branch.
5. Move each package's `.github/` aside: delete `<pkg>/.github/` (workflows and Dependabot are rebuilt at the root in stories 06/07; the old files stay in history for reference).

Also write `port-branch.sh <pkg|root> <branch>`, which rewrites one branch of an old repo with the same filter-repo arguments and fetches it into the monorepo as `<branch>`. filter-repo is deterministic, so the rewritten commits of `main` get the same hashes as in the import. The ported branch therefore shares a merge base with `develop`. For a branch that exists in several repos (`feat/bookmark-device-sync` in ui, shared and root), the script merges the parts into one monorepo branch.

Tags are **not** pushed in this story. Story 12 pushes them together with the merge.

## Acceptance criteria

- [ ] Given the branch `chore/monorepo`, when running `git ls-files -s | awk '$1 == "160000"'`, then nothing is printed (no gitlinks), and `.gitmodules` doesn't exist anywhere.
- [ ] Given the branch, when running `git log --oneline -- ui/ | wc -l`, then the count is at least the number of commits on ui `main` (≥ 1068 if v5 was released). The same holds for db (≥ 310), scraper (≥ 393) and shared (≥ 8).
- [ ] Given the local tags, when running `git tag -l 'ui@*' | wc -l` (and `db@*`, `scraper@*`), then the counts match the source repos (473, 136, 170), and no unprefixed `v*` tag was created. The format `<pkg>@<version>` is the one changesets uses for new releases (story 07).
- [ ] Given `git blame ui/src/lib/backend/trpc/router.ts`, then lines show their original pre-migration commits.
- [ ] Given the tree at `chore/monorepo`, when diffing each folder against the matching source repo's `main` tree (`git diff --stat <src-main> -- ` after filter), then the only differences are the removed `.github/`, `.gitmodules` and nested `src/**/shared/common` gitlinks.
- [ ] Given `port-branch.sh ui feat/bookmark-device-sync` on a scratch copy, then the result has a merge base with `chore/monorepo` that lies inside the imported ui history (not the root commit).
- [ ] The scripts are idempotent: running them twice from scratch produces the same commit hashes for the imported history.

## Technical notes

- Scripts: `docs/plans/0006-pnpm-monorepo-vps-hosting/scripts/import-history.sh` and `scripts/port-branch.sh` (same place as earlier epics keep their scripts). Bash, `set -euo pipefail`, scratch dir via `mktemp -d`.
- Prerequisite: `git-filter-repo` (`pip install git-filter-repo` or `apt-get install git-filter-repo`). The script checks for it and its version.
- Tag rename syntax: `--tag-rename 'v:<pkg>@'` replaces the prefix `v`, so `v1.9.0` becomes `<pkg>@1.9.0` and `v5.0.0-next.23` becomes `ui@5.0.0-next.23`. First check that every source tag starts with `v` (`git tag | grep -v '^v'` is empty). Tags that don't would keep their old name and could collide.
- Merge commits must stay merge commits. Note in the script header that the PR in story 12 must be merged with "Create a merge commit", never squash or rebase.
- Root `CLAUDE.md` mentions submodules; that is updated in story 04, not here.
- Paths stay as they are: `db/`, `scraper/`, `shared/`, `ui/`.

## Testing

- Run the import into a scratch clone of the root, check the acceptance criteria with the listed commands, then run it again and compare `git rev-parse chore/monorepo` between runs.
- Dry-run `port-branch.sh` for every branch listed in story 01's handoff.

## Out of scope

- Making the code build (story 03).
- Pushing tags or branches to GitHub (story 12).

# 12: Land the monorepo on GitHub

**Epic:** [0006 pnpm monorepo and self-hosted UI](README.md)
**Owner:** Human
**Status:** Todo
**Depends on:** 10
**Size:** L — repo settings, a release token, package permissions, a history-preserving merge, branch setup and archiving four repos; several steps are hard to undo

## User story

As the maintainer, I want the monorepo branch merged into `Robin-w151/orfarchiv` with working CI, releases and images, and the old repos archived, so that all work happens in one place from now on.

## Description

Repo settings, secrets, ghcr package permissions and archiving can only be done by the owner. The merge must keep the imported history and the tags. Deploys stay off (`DEPLOY_ENABLED` unset) until story 13.

### Runbook

#### Prerequisites

- [ ] Stories 02–10 done on branch `chore/monorepo`, PR open against `main`, all CI checks green.
- [ ] Admin on `Robin-w151/orfarchiv` and the four old repos. `gh` logged in.
- [ ] The local clone where story 02 created the prefixed tags (or rerun `import-history.sh`, which recreates them deterministically).

#### Steps

1. **Review the PR**
   ```sh
   gh pr diff <PR> --name-only | cut -d/ -f1 | sort | uniq -c
   gh pr checks <PR>
   ```
   Skim the root files (`package.json`, `pnpm-workspace.yaml`, `.github/`, `deploy/`) and `ui/src/hooks.server.ts`. The detailed review is story 15.
   **Expected:** checks green, no unexpected top-level folders.

2. **Create the changesets token**
   PRs opened with the default `GITHUB_TOKEN` don't trigger other workflows, so the Version Packages PR would never get its `ci-ok` check. Create a fine-grained PAT: `GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token`:
   - Resource owner: `Robin-w151`, Repository access: **Only select repositories** → `orfarchiv`
   - Permissions: Contents **Read and write**, Pull requests **Read and write** (Metadata read is added automatically)
   - Expiration: the longest you accept. Put a calendar reminder to rotate it.
   Then `orfarchiv → Settings → Secrets and variables → Actions → New repository secret`: name `CHANGESETS_TOKEN`, value = the token.
   Docs: https://github.com/changesets/action#with-publishing
   **Expected:** the secret is listed. The old `SSH_SIGNING_KEY*`/`GIT_NAME`/`GIT_EMAIL` secrets are **not** needed (changesets commits through the GitHub API, which makes verified commits).

3. **Give the repo access to the existing ghcr packages**
   For `orfarchiv-db` and `orfarchiv-scraper` (and `orfarchiv-ui` if it already exists): `https://github.com/users/Robin-w151/packages/container/<package>/settings` → `Manage Actions access → Add Repository → orfarchiv → Role: Admin` (Admin also allows story 10's version cleanup).
   Docs: https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility
   **Expected:** `orfarchiv` listed with role Admin on each package.

4. **Enable Pages for Storybook**
   `orfarchiv → Settings → Pages → Build and deployment → Source: GitHub Actions`.

5. **Push the prefixed tags (before merging)**
   They link the imported history to the old releases, and stop `changeset publish` from re-tagging the current versions.
   ```sh
   cd <MONOREPO_CLONE>
   git push origin 'refs/tags/db@*' 'refs/tags/scraper@*' 'refs/tags/ui@*'
   git ls-remote --tags origin | grep -c -e 'tags/db@' -e 'tags/scraper@' -e 'tags/ui@'
   ```
   - `<MONOREPO_CLONE>`: the clone with branch `chore/monorepo` and the tags from story 02.
   **Expected:** the count is 779 (136 + 170 + 473, or the counts from story 02 if they differ).

6. **Merge the PR with a merge commit**
   In the PR, choose **Create a merge commit** (not "Squash and merge", not "Rebase and merge", because both would drop the imported history). If the repo only allows squash: `Settings → General → Pull Requests → Allow merge commits` first.
   **Expected:** `git log --oneline origin/main -- ui/ | wc -l` > 1000.

7. **Create `develop` and make it the default**
   ```sh
   git fetch origin && git push origin origin/main:refs/heads/develop
   gh repo edit Robin-w151/orfarchiv --default-branch develop
   ```
   **Expected:** the repo page shows `develop` as default.

8. **Rulesets for `main` and `develop`**
   `Settings → Rules → Rulesets → New branch ruleset`, name `protect`, target `main` and `develop`: Require a pull request; Require status checks → `ci-ok`; Block force pushes. No bypass is needed: versions are bumped through the Version Packages PR, and releases on `main` only push tags. Don't add tag rulesets for `*@*`, because the workflow creates those tags.
   **Expected:** a test push to `develop` without a PR is rejected.

9. **Publish the first ui image**
   ```sh
   gh workflow run images.yaml -R Robin-w151/orfarchiv -f package=ui -f tag=ui@5.0.0
   gh run watch -R Robin-w151/orfarchiv
   ```
   - Use the latest ui tag on `main` if it isn't `ui@5.0.0` (`git tag -l 'ui@*' --sort=-v:refname | grep -v next | head -1`).
   **Expected:** `ghcr.io/robin-w151/orfarchiv-ui:5.0.0` exists (`Packages` in the repo sidebar). If the package is new, set it to public or keep it private and plan `docker login` in story 13. Then repeat step 3 for `orfarchiv-ui`.

10. **Check a real release round**
    Merge a small real change with a changeset into `develop`, e.g. a scraper fix from the backlog with `pnpm changeset` → `scraper: patch`, or the Dependabot PR with a patch changeset added.
    **Expected:** a "chore: version packages" PR against `develop` appears with a verified commit and a running `ci-ok`. Merge it, then merge `develop` → `main`. The release workflow creates the tag `scraper@<next>` and a GitHub release, and pushes the image `orfarchiv-scraper:<next>`. `develop.yaml` builds `ui:develop-<sha>` if ui changed. Deploy jobs are **skipped** because `DEPLOY_ENABLED` isn't set yet.

11. **Port in-flight branches**
    For each branch from story 01's list:
    ```sh
    docs/plans/0006-pnpm-monorepo-vps-hosting/scripts/port-branch.sh <REPO> <BRANCH>
    git push origin <BRANCH>
    ```
    **Expected:** the branch is on GitHub and `git merge-base origin/develop <BRANCH>` is a commit from the imported history.

12. **Archive the old repos**
    For each of `orfarchiv-db`, `orfarchiv-scraper`, `orfarchiv-shared`, `orfarchiv-ui`:
    1. Edit `README.md` in the GitHub UI and put at the top: `> **Moved** to [Robin-w151/orfarchiv](https://github.com/Robin-w151/orfarchiv/tree/develop/<pkg>). This repository is archived.` Commit directly to the default branch.
    2. `Settings → General → Danger Zone → Archive this repository`.
    **Expected:** the repos are read-only with the banner. Note: Vercel keeps serving the last production deployment of `orfarchiv-ui`. New Vercel deployments are no longer possible, so do story 13 and 14 soon.

#### Verify

```sh
gh api repos/Robin-w151/orfarchiv --jq .default_branch            # develop
git ls-remote https://github.com/Robin-w151/orfarchiv.git | grep -c 'refs/tags/ui@'
for r in db scraper shared ui; do gh api repos/Robin-w151/orfarchiv-$r --jq '.name + " archived=" + (.archived|tostring)'; done
docker manifest inspect ghcr.io/robin-w151/orfarchiv-ui:5.0.0 >/dev/null && echo ui-image-ok
```
**Expected:** `develop`, a tag count > 400, four `archived=true`, `ui-image-ok`.

#### Rollback

- Before step 6: delete the pushed tags (`git push origin --delete <tag>` in a loop), and nothing else changed.
- After step 6: revert the merge on `main` (`git revert -m 1 <merge-sha>`) and restore `.gitmodules` from the parent. The old repos still work until they are archived.
- Archiving (step 12): `Settings → Unarchive this repository` is possible at any time.

#### Hand back to Claude

- The ui image tag published in step 9, and whether the `orfarchiv-ui` package is public or private.
- The expiry date of `CHANGESETS_TOKEN` (for the epic notes).
- Any failed workflow run URLs.

#### Troubleshooting

- **`denied: permission_denied: write_package`** in the image job → step 3 is missing for that package.
- **Version Packages PR has no `ci-ok` check / is stuck "Expected — Waiting for status"** → the action used `GITHUB_TOKEN` instead of `CHANGESETS_TOKEN`, or the token lacks Pull requests write (step 2).
- **`changeset publish` tags an old version again** → the imported tags weren't pushed (step 5). Delete the duplicate tag and release, push the tags, and rerun.
- **Storybook deploy fails with "Pages not enabled"** → step 4.

## Acceptance criteria

- [ ] Given `Robin-w151/orfarchiv`, then `develop` is the default branch, `main` and `develop` are protected by `ci-ok`, and the full imported history and the prefixed tags are on GitHub.
- [ ] Given a change with a changeset for one package, promoted via the Version Packages PR and `develop` → `main`, then that package (and only it) is tagged, released and its image pushed.
- [ ] Given ghcr, then `orfarchiv-ui:<current version>` exists and is pullable.
- [ ] Given the four old repos, then they are archived with a "Moved" note.
- [ ] Given the in-flight branches, then they exist in the monorepo with shared history.

## Technical notes

- Repo files involved: `.github/workflows/{ci,release,images,develop,deploy,preview,storybook}.yaml`, `.github/dependabot.yml`.
- The root repo had no tags before (`git tag` was empty), so the prefixed tags can't collide.

## Out of scope

- Anything on the VPS (story 13). DNS (stories 11, 14).

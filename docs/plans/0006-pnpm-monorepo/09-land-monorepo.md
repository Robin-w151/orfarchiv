# 09: Land the monorepo on GitHub

**Epic:** [0006 pnpm monorepo](README.md)
**Owner:** Human
**Status:** Todo
**Depends on:** 07, 08
**Size:** M — repo settings, a release token, package permissions, a history-preserving merge and branch setup; the merge and tag push are hard to undo

## User story

As the maintainer, I want the monorepo branch merged into `Robin-w151/orfarchiv` with working CI, releases and images, so that all work can move to one place (Vercel and archiving follow in story 10).

## Description

Repo settings, secrets and ghcr package permissions can only be done by the owner. The merge must keep the imported history and the tags. Vercel keeps deploying from the old `orfarchiv-ui` repo until story 10.

### Runbook

#### Prerequisites

- [ ] Stories 02–08 done on branch `chore/monorepo`, PR open against `main`, all CI checks green.
- [ ] Admin on `Robin-w151/orfarchiv` and the five old repos. `gh` logged in.
- [ ] The local clone where story 02 created the prefixed tags (or rerun `import-history.sh`, which recreates them deterministically).

#### Steps

1. **Review the PR**
   ```sh
   gh pr diff <PR> --name-only | cut -d/ -f1 | sort | uniq -c
   gh pr checks <PR>
   ```
   Skim the root files (`package.json`, `pnpm-workspace.yaml`, `.github/`, `.changeset/`) and `ui/vercel.json`. The detailed review is story 11.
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
   For `orfarchiv-db`, `orfarchiv-relay` and `orfarchiv-scraper`: `https://github.com/users/Robin-w151/packages/container/<package>/settings` → `Manage Actions access → Add Repository → orfarchiv → Role: Write`.
   Docs: https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility
   **Expected:** `orfarchiv` listed with role Write on all three packages. Their visibility doesn't change (`orfarchiv-relay` is public, so the VPS pulls it without login).

4. **Enable Pages for Storybook**
   `orfarchiv → Settings → Pages → Build and deployment → Source: GitHub Actions`.

5. **Push the prefixed tags (before merging)**
   They link the imported history to the old releases, and stop `changeset publish` from re-tagging the current versions.
   ```sh
   cd <MONOREPO_CLONE>
   git push origin 'refs/tags/db@*' 'refs/tags/relay@*' 'refs/tags/scraper@*' 'refs/tags/ui@*'
   git ls-remote --tags origin | grep -c -e 'tags/db@' -e 'tags/relay@' -e 'tags/scraper@' -e 'tags/ui@'
   ```
   - `<MONOREPO_CLONE>`: the clone with branch `chore/monorepo` and the tags from story 02.
   **Expected:** the count is 782 (136 db + 1 relay + 170 scraper + 475 ui, or the counts from story 02 if they differ).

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

9. **Check a real release round**
    Merge a small real change with a changeset into `develop`, e.g. a scraper fix from the backlog with `pnpm changeset` → `scraper: patch`, or the Dependabot PR with a patch changeset added.
    **Expected:** a "chore: version packages" PR against `develop` appears with a verified commit and a running `ci-ok`. Merge it, then merge `develop` → `main`. The release workflow creates the tag `scraper@<next>` and a GitHub release, and pushes the image `orfarchiv-scraper:<next>`.

10. **Port in-flight branches**
    For each branch from story 01's list (skip this step if it's empty):
    ```sh
    docs/plans/0006-pnpm-monorepo/scripts/port-branch.sh <REPO> <BRANCH>
    git push origin <BRANCH>
    ```
    **Expected:** the branch is on GitHub and `git merge-base origin/develop <BRANCH>` is a commit from the imported history.

#### Verify

```sh
gh api repos/Robin-w151/orfarchiv --jq .default_branch            # develop
git ls-remote https://github.com/Robin-w151/orfarchiv.git | grep -c 'refs/tags/ui@'
docker manifest inspect ghcr.io/robin-w151/orfarchiv-scraper:latest >/dev/null && echo scraper-image-ok
```
**Expected:** `develop`, a tag count > 400, `scraper-image-ok`.

#### Rollback

- Before step 6: delete the pushed tags (`git push origin --delete <tag>` in a loop), and nothing else changed.
- After step 6: revert the merge on `main` (`git revert -m 1 <merge-sha>`) and restore `.gitmodules` from the parent. The old repos and Vercel still work, because nothing was archived or reconnected yet.

#### Hand back to Claude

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
- [ ] Given the in-flight branches, then they exist in the monorepo with shared history.

## Technical notes

- Repo files involved: `.github/workflows/{ci,release,images,storybook,test}.yaml`, `.changeset/config.json`, `.github/dependabot.yml`.
- The root repo had no tags before (`git tag` was empty), so the prefixed tags can't collide.

## Out of scope

- Connecting Vercel to the monorepo and archiving the old repos (story 10).

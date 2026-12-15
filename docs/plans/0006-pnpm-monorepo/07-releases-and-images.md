# 07: Per-package releases with changesets

**Epic:** [0006 pnpm monorepo](README.md)
**Owner:** Claude
**Status:** Todo
**Depends on:** 05, 06
**Size:** M — changesets supports pnpm workspaces natively; the open details are the shared → consumer bump, release on `main` from versions bumped on `develop`, and the token for the Version Packages PR

## User story

As the maintainer, I want each package versioned on purpose with changesets, released when `develop` is promoted to `main`, and its image published automatically, so that releases work from one repo with readable changelogs and no tag-parsing magic.

## Description

**Release flow** (replaces semantic-release, and drops ui's `next` prereleases. `develop.orfarchiv.news` is deployed by Vercel on every develop push that touches ui, see story 08):

1. A PR into `develop` that should ship something adds a changeset (`pnpm changeset`): the affected packages, the bump type, and a one-line summary. Pure `chore`/`ci`/`docs`/`test` PRs don't need one.
2. On every push to `develop`, `changesets/action` opens or updates a **"Version Packages" PR against `develop`**. It runs `changeset version`, which bumps `<pkg>/package.json`, writes `<pkg>/CHANGELOG.md` and deletes the consumed changeset files.
3. Merge the Version Packages PR when you want to cut a release, then merge `develop` → `main` as today.
4. On push to `main`, `changeset publish` creates a git tag `<pkg>@<version>` for every package whose current version has no tag yet (all packages are private, so nothing goes to npm). The action creates a GitHub release per tag with the changelog entry. Then the image job builds the released packages.

No back-merge from `main` to `develop` is needed, because versions are bumped on `develop`.

**Config**

- Root devDependencies: `@changesets/cli`, `@changesets/changelog-github`.
- `.changeset/config.json`:
  ```json
  {
    "$schema": "https://unpkg.com/@changesets/config/schema.json",
    "changelog": ["@changesets/changelog-github", { "repo": "Robin-w151/orfarchiv" }],
    "commit": false,
    "baseBranch": "develop",
    "access": "restricted",
    "updateInternalDependencies": "patch",
    "privatePackages": { "version": true, "tag": true },
    "ignore": []
  }
  ```
- Root scripts: `changeset` → `changeset`, `version-packages` → `changeset version && pnpm install --lockfile-only`, `release` → `changeset publish`.
- **shared → consumers:** `@orfarchiv/shared` is versioned (private, starting at its current `1.0.0`), and consumers depend on it with `workspace:^` (story 03). A changeset that bumps only `shared` must also produce patch bumps for db, relay, scraper and ui. First verify this with `pnpm changeset status --verbose` on a scratch changeset. If changesets doesn't bump dependents for `workspace:^`, fall back to a documented rule: shared changesets list the affected consumers explicitly. Optionally enforce it with a check in story 06's changeset job.
- Delete the `.releaserc.json` files and the semantic-release devDependencies in db, relay, scraper and ui, and the `conventional-changelog-*` overrides in `pnpm-workspace.yaml`.
- Root `README.md`: a short "Releasing" section covering steps 1–4 above, plus "redeploy without code change = a patch changeset with summary `Redeploy`" (replaces `ci(redeploy)`).

**Workflow `.github/workflows/release.yaml`**

- `on: push` to `develop` and `main`. `concurrency: release-${{ github.ref }}`.
- Job `version` (develop only): `changesets/action` with `version: pnpm version-packages`, `title: "chore: version packages"`, `commit: "chore: version packages"`, `commitMode: github-api` (verified commits without the SSH signing key), `GITHUB_TOKEN: ${{ secrets.CHANGESETS_TOKEN }}`. A PR opened with the default `GITHUB_TOKEN` wouldn't trigger `ci.yaml`, so the required `ci-ok` check would never run. `CHANGESETS_TOKEN` is a fine-grained PAT or GitHub App token with contents + pull-requests write (story 09).
- Job `publish` (main only): `changesets/action` with `publish: pnpm release` and `createGithubReleases: true`. It outputs `published` and `publishedPackages` (JSON `[{ name, version }]`).
- **Job `image`** (main only, matrix over `publishedPackages` filtered to `db`, `relay` and `scraper`; ui is deployed by Vercel and gets no image, as today): check out the tag `<pkg>@<version>`, then buildx multi-arch (`linux/amd64,linux/arm64`) with the story 05 Dockerfile and context `.`, and push `ghcr.io/robin-w151/orfarchiv-<pkg>:<version>` and `:latest`. Build args: `VERSION`, `APP_COMMIT_HASH` (short SHA of the tag). `permissions: packages: write`, GHA cache.

**Workflow `.github/workflows/images.yaml`**: `workflow_dispatch` with inputs `package` (`db`/`relay`/`scraper`) and `tag` (e.g. `db@1.9.0`). It (re)builds and pushes the image for an existing tag, e.g. after a base-image security fix.

**Dependabot.** Its monthly group PR has no changeset. When merging it, add one patch changeset for the packages whose dependencies changed (or ask Claude to). Automating this is out of scope.

**App link.** `ui/src/lib/components/settings/info/Info.svelte`: the version link becomes `https://github.com/Robin-w151/orfarchiv/releases/tag/ui%40{appVersion}` and the commit link `…/orfarchiv/tree/{appCommitHash}` (today: `orfarchiv-ui/tree/v…`). On develop the version may not be tagged yet. That's acceptable, because develop shows the commit link too (`PUBLIC_APP_MODE=dev`).

## Acceptance criteria

- [ ] Given a PR into `develop` with a changeset `db: patch`, when it is merged, then a "chore: version packages" PR against `develop` exists. It bumps `db/package.json` to `1.9.1`, adds `db/CHANGELOG.md` with a PR link, has a verified commit, and `ci-ok` runs on it.
- [ ] Given a changeset bumping only `@orfarchiv/shared`, then the Version Packages PR also bumps db, relay, scraper and ui by patch (or the fallback rule is documented and checked).
- [ ] Given the Version Packages PR merged and `develop` merged to `main`, then tags `db@1.9.1` (and `@orfarchiv/shared@<v>` if bumped) exist, a GitHub release "db@1.9.1" with the changelog entry exists, and `ghcr.io/robin-w151/orfarchiv-db:1.9.1` plus `:latest` are pushed for amd64 and arm64. Packages without version changes get no tag and no image.
- [ ] Given a push to `main` with no new versions, then `publish` does nothing and no image job runs.
- [ ] Given `images.yaml` dispatched with `package=db`, `tag=db@1.9.0`, then `ghcr.io/robin-w151/orfarchiv-db:1.9.0` is rebuilt and pushed (without moving `latest` if a newer version exists).
- [ ] Given Einstellungen → Info in a production ui build, then the version links to the `ui@<version>` GitHub release.
- [ ] `git grep -n semantic-release -- ':!**/CHANGELOG.md' ':!docs/'` returns nothing.

## Technical notes

- Old tags were imported as `ui@5.0.0`, `db@1.9.0`, … (story 02), so the history and new releases use one tag format. changesets reads versions from `package.json`, not from tags, so existing tags can't confuse it. They only stop `changeset publish` from re-tagging the current versions.
- Check that `changeset publish` tags private packages and prints `New tag:` lines (the action builds `publishedPackages` from them). If it doesn't, use a small `release` script: `changeset tag && git push --follow-tags`, and compute `publishedPackages` from the new tags.
- `changeset version` doesn't change pnpm's lockfile for workspace versions in most cases, but run `pnpm install --lockfile-only` anyway so `--frozen-lockfile` stays green.
- The image job must not run for `@orfarchiv/shared` or `ui`. A ui release on `main` is deployed by Vercel's production build of the same commit (story 08).

## Testing

- Locally: `pnpm changeset`, `pnpm changeset status --verbose`, then `pnpm version-packages` on a scratch branch, and check the bumps and changelogs. Don't commit them.
- End to end on a scratch fork: changeset PR → Version Packages PR → develop → main, then check tags, releases and images (pushed to the fork's ghcr namespace).

## Out of scope

- Deploying db/relay/scraper images (still done by hand in the VPS compose file). Vercel build rules (story 08). Automatic changesets for Dependabot PRs.

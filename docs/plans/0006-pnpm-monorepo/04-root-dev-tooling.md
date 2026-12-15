# 04: Root dev tooling

**Epic:** [0006 pnpm monorepo](README.md)
**Owner:** Claude
**Status:** Todo
**Depends on:** 03
**Size:** S — config moves and deletions following existing patterns; no new logic

## User story

As a developer, I want one set of git hooks, commit rules and editor/devcontainer settings at the root, so that working in any package feels the same and needs no per-repo setup.

## Description

- **husky at the root.** Add `husky`, `lint-staged`, `@commitlint/cli` and `@commitlint/config-conventional` to the root `devDependencies`, and set `"prepare": "husky"` in the root `package.json`. Add a single `.husky/`:
  - `commit-msg`: `if [ "$CI" != "true" ]; then pnpm exec commitlint --edit "$1"; fi`
  - `pre-commit`: `if [ "$CI" != "true" ]; then pnpm exec lint-staged; fi`. The ui-specific `pnpm --filter ui check` and `test:unit` run only when staged files touch `ui/` or `shared/`, as today's ui hook does (e.g. a small script or `lint-staged` function config).
- **commitlint.** Root `commitlint.config.js` extends `@commitlint/config-conventional`. Allowed types follow `.claude/CLAUDE.md` (`chore`, `ci`, `fix`, `feat`, `test`). Scopes are free-form. Recommend `ui`, `db`, `relay`, `scraper`, `shared`, `deps`, but don't enforce them. Commit messages only keep the history readable; versions come from changesets (story 07).
- **lint-staged.** Keep the per-package `.lintstagedrc.json` files (lint-staged uses the nearest config per staged file) so each package runs its own prettier/eslint.
- **Remove per-package duplicates:** `<pkg>/.husky/`, `<pkg>/commitlint.config.js`, and the husky/commitlint/lint-staged devDependencies in the packages.
- **Devcontainer.** In `.devcontainer/Dockerfile`, install pnpm with corepack or `npm i -g pnpm@<pinned>`. Run safe-chain setup for pnpm if supported (story 03). Keep the husky init script (fnm). Delete `install-deps.sh`, and if wanted add `postCreateCommand: pnpm install` to `devcontainer.json`. Remove `NODE_OPTIONS=--experimental-require-module` from `docker-compose.yml`.
- **VS Code.** `.vscode/launch.json`: `runtimeExecutable` `pnpm`, `runtimeArgs` `["--filter", "ui", "run", "<script>"]`, `cwd` root. Drop `runtimeVersion` 24.15.0 if it's outdated, and drop `NODE_OPTIONS`. `.vscode/settings.json`: `eslint.packageManager` → `pnpm`, remove `git.detectSubmodules`, add `eslint.workingDirectories: [{ "mode": "auto" }]`. Delete `ui/.vscode/` if it only duplicates these.
- **`.gitignore`** at the root: add `node_modules/`, and keep each package's own `.gitignore`.
- **Root `README.md`:** replace the submodule notes with "Development: `pnpm install`, `pnpm dev`, …" and keep the component list, adding the missing Relay and Shared entries. Change `ui/README.md` prerequisites (`git clone --recursive`, npm) to pnpm. In `ui/README.md`, point the Tests badge to the root repo's `test.yaml` (story 06) and the Storybook link to the new Pages URL. The Vercel deployment badge stays. In `relay/README.md`, replace the submodule/npm steps under "Development" with pnpm and link `shared/` by path; in `ui/README.md` change the local relay command to `PORT=3004 pnpm --filter relay start`.
- **`.claude/CLAUDE.md`:** replace the submodule branch rule with "This is a pnpm monorepo (`db`, `relay`, `scraper`, `shared`, `ui`); create branches in the root repo." Change "Prefer the scripts provided by `package.json`" to mention `pnpm --filter <pkg> <script>`.

## Acceptance criteria

- [ ] Given a fresh clone and `pnpm install`, when committing with message `foo`, then commitlint rejects it. With `chore: foo` the commit succeeds.
- [ ] Given a staged badly formatted `.ts` file in `db/src`, when committing, then lint-staged runs db's prettier/eslint on it only.
- [ ] Given a staged change in `ui/src`, when committing, then `ui` check and unit tests run. Given a change in `db/` only, they don't.
- [ ] `find . -name .husky -not -path ./node_modules/\* -type d` lists only `./.husky`, and `find . -name commitlint.config.js -not -path '*/node_modules/*'` lists only the root.
- [ ] Given the devcontainer rebuilt from `.devcontainer/`, when it starts, then `pnpm --version` matches `packageManager`, and `pnpm dev` serves the UI on port 3001.
- [ ] The VS Code launch configs "UI Dev" and "UI Unit Tests" start successfully.
- [ ] `git grep -n -i submodule -- ':!docs/' ':!**/CHANGELOG.md'` returns nothing.

## Technical notes

- husky 9 must be installed at the git root. `"prepare": "husky"` in the root `package.json` is enough.
- The CI env check (`$CI`) stays, because release jobs commit with hooks installed.

## Testing

- Manual: the acceptance cases above in the devcontainer.

## Out of scope

- CI workflows (story 06).

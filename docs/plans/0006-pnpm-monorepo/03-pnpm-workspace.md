# 03: pnpm workspace and shared package

**Epic:** [0006 pnpm monorepo](README.md)
**Owner:** Claude
**Status:** Todo
**Depends on:** 02
**Size:** L — touches every package; pnpm's strict `node_modules` can surface hidden undeclared deps in SvelteKit, Storybook and Vite, and shared-as-package needs Vite/TS/Bun resolution to agree

## User story

As a developer, I want one `pnpm install` at the root and `shared` as a workspace package, so that I can change shared code and use it in db, relay, scraper and ui in the same commit.

## Description

Turn the imported folders into a pnpm workspace on `chore/monorepo`.

**Root files**

- `package.json`: `"name": "orfarchiv"`, `"private": true`, `"type": "module"`, `"packageManager": "pnpm@<exact>"`, `"engines": { "node": "24.x" }`, scripts that run across packages:
  - `lint` → `pnpm -r lint`
  - `test` → `pnpm -r --if-present test` and the ui unit tests (`test:unit`). Either add a `test` alias in ui or call it explicitly.
  - `build` → `pnpm -r --if-present build`
  - `check` → `pnpm --filter ui check`
  - `dev` → `pnpm --filter ui dev`
- `pnpm-workspace.yaml`:
  - `packages: [db, relay, scraper, shared, ui]`
  - `catalog:` for every dependency with the same version in ≥ 2 packages (e.g. `effect`, `mongodb`, `vitest`, `@vitest/coverage-v8`, `eslint`, `@eslint/js`, `prettier`, `typescript-eslint`, `globals`, `jsdom`, `@types/jsdom`, `@types/node`, `@mozilla/readability`, `vite`, `dotenv-flow`, `winston`, `@effect/platform-node`; include only those that really match). Packages use `"catalog:"`. TypeScript stays per package (db 5.9.3, others 6.0.3).
  - `overrides:` merged from the five `package.json` `overrides`: `glob >=10.5.0`, `conventional-changelog-*` (ui needs `conventional-changelog-conventionalcommits >=10.0.0`, the others `>=8.0.0`, so use ui's; story 07 drops both with semantic-release), `bson 7.2.0`, relay's `@effect/platform-node>undici 8.12.2` and `@effect/platform-node>redis 6.2.1`, `@effect/platform-node-shared: $@effect/platform-node` (check that `$` references work for pnpm overrides; otherwise pin the version), and the ui `@vercel/*>@sveltejs/kit` entries (as scoped overrides `@vercel/analytics>@sveltejs/kit`, `@vercel/speed-insights>@sveltejs/kit`), keeping the comment that they can go once those packages declare SvelteKit 3 as a peer.
  - The allow-list for install scripts (`onlyBuiltDependencies` or `allowBuilds`, depending on the pnpm version): at least `bun`, `esbuild`. Run `pnpm approve-builds` to find the rest, and keep the list minimal.
- `.npmrc`: `engine-strict=true`, `update-notifier=false` (moved from `ui/.npmrc`, which is deleted).
- `pnpm-lock.yaml` generated; all five `package-lock.json` deleted.

**`shared` → `@orfarchiv/shared`**

- `shared/package.json`: `"name": "@orfarchiv/shared"`, `"private": true`, `"exports": { "./*": "./src/*.ts" }`. Keep the peer dependencies. Mark `jsdom` and `@mozilla/readability` optional via `peerDependenciesMeta`, because db and relay don't use `storyContent/`.
- Consumers add `"@orfarchiv/shared": "workspace:^"` to `dependencies`. `workspace:^` rather than `*`, so changesets can bump consumers when shared changes (story 07). db and scraper run the TS source with Bun, relay bundles it with Vite and runs on Node, and ui uses it in both the server and the client bundle (`relay/` protocol for bookmark sync).
- Add `"private": true` to `db`, `relay`, `scraper` and `ui` (they're not published to npm, and changesets treats every package as private).
- Rewrite all `#common/<path>` imports (13 files in db, 2 in relay, 8 in scraper, 15 in ui; 38 on 2026-12-15) to `@orfarchiv/shared/<path>`, without the `.ts` extension. Then remove the `#common/*` entries from the `imports` field of each `package.json`. ui keeps `#lib/*`.
- `scraper/src/services/content.spec.ts` also reads fixtures by path (`../shared/common/src/storyContent/fixtures/`). Point it to `../../../shared/src/storyContent/fixtures/`.
- `db/tsconfig.json`: replace the `src/shared/common/...` excludes. db must not type-check `storyContent`. Either keep db from importing it (it doesn't today) or add `skipLibCheck`-style handling, and check that `tsc --noEmit` in db doesn't follow `@orfarchiv/shared/storyContent`.
- `relay/tsconfig.json`: remove the `src/shared/common` exclude. `tsc --noEmit` in relay must not follow `storyContent` either.
- Remove the remaining submodule paths: `src/lib/shared/common/` in ui's and `src/shared/common/` in db's, relay's and scraper's `eslint.config.js`, the same paths in the `.prettierignore` files, and the `exclude` in db's and relay's `vitest.config.ts`.
- Update `shared/README.md` to say how the package is consumed now: as a workspace package instead of a submodule.

**Per-package cleanup**

- Remove `"prepare": "husky"` from db, relay, scraper and shared, and change ui's `prepare` to `svelte-kit sync`. husky moves to the root in story 04.
- Change `packageManager`/`engines` per package: drop `packageManager` (root owns it) and keep `engines`.
- `ui/package.json` `prepare` uses `npx svelte-kit sync` → `svelte-kit sync`.

## Acceptance criteria

- [ ] Given a clean clone of `chore/monorepo`, when running `pnpm install --frozen-lockfile`, then it succeeds with no "ignored build scripts" warning for the allow-listed deps and no unmet peer warnings except documented ones.
- [ ] Given the workspace, when running `pnpm lint`, `pnpm test`, `pnpm check` and `pnpm build` at the root, then all pass.
- [ ] Given `pnpm --filter db start -- --help` and `pnpm --filter scraper start -- --help`, then both CLIs start under Bun and print their help.
- [ ] Given `PORT=3004 RELAY_ALLOWED_ORIGINS=http://localhost:3001 pnpm --filter relay start`, then `curl -s localhost:3004/health` returns `"status":"ok"`, and the UI started with `PUBLIC_SYNC_RELAY_URL=ws://localhost:3004/ws` syncs bookmarks between two browser profiles.
- [ ] Given `pnpm dev` with the devcontainer MongoDB, when opening http://localhost:3001, then the news list loads and a search works.
- [ ] Given a temporary change in `shared/src/targets/targets.ts` (e.g. a renamed export), when running `pnpm -r --no-bail lint` and `pnpm check`, then db, scraper (lint) and ui (check, because ui's `lint` doesn't type-check) report it. The same change in `shared/src/relay/relay.constants.ts` is reported by relay and ui. Revert both afterwards.
- [ ] `git grep -n "#common/"` and `git grep -n "shared/common"` return nothing outside `docs/`.
- [ ] No `package-lock.json` remains, and `shamefully-hoist`/`node-linker=hoisted` are not set (or a comment in `.npmrc` explains why a specific `public-hoist-pattern` is needed).
- [ ] `pnpm why <pkg>` for any `catalog:` dependency shows a single version.

## Technical notes

- Undeclared dependencies: expect failures from packages that were only reachable through hoisting (Storybook addons, `@types/*`, eslint plugins). Declare them in the package that imports them.
- Vite treats symlinked workspace packages as source, so `@orfarchiv/shared` gets bundled into the ui server build and the db/relay/scraper `vite build` outputs. Check that `ui/build/server` and `relay/dist/relay.js` contain no bare import of `@orfarchiv/shared`. If it does, add it to `ssr.noExternal` of that package.
- Svelte check/TS: ui's tsconfig extends `$app/tsconfig` with `moduleResolution: bundler`. `exports` with a `./*` pattern pointing to `.ts` files works there. Verify that `svelte-check` resolves types.
- Bun resolves `exports` from `node_modules/@orfarchiv/shared` (a symlink) natively.
- Aikido safe-chain: check whether `aikido-pnpm` exists. If yes, document `aikido-pnpm install` as the install command; if not, set `minimumReleaseAge` in `pnpm-workspace.yaml` (Dependabot already has a 2-day cooldown) and note the decision in the epic.
- `NODE_OPTIONS=--experimental-require-module` from the devcontainer/launch configs is irrelevant on Node 24 (dealt with in story 04).

## Testing

- The acceptance commands above, from a clean clone (`git clean -xfd` and an empty pnpm store, or a fresh devcontainer).
- Existing unit tests (db, relay, scraper, shared, ui) and the scraper integration test (`scraper/test.sh` against the devcontainer MongoDB) must pass unchanged.

## Out of scope

- husky/commitlint/lint-staged at the root, devcontainer, VS Code (story 04).
- Dockerfiles (story 05) and CI (story 06).

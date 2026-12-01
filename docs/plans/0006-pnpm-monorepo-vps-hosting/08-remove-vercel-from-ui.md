# 08: Remove Vercel from the UI

**Epic:** [0006 pnpm monorepo and self-hosted UI](README.md)
**Owner:** Claude
**Status:** Todo
**Depends on:** 03
**Size:** M — many small removals across config, components and tests, plus one new server hook with tests

## User story

As the maintainer, I want the UI to build only for adapter-node and to send its own security headers, so that it runs the same way on the VPS, locally and in previews, with no Vercel-only code left.

## Description

**Adapter and build**

- `ui/vite.config.ts`: remove `adapterVercel`, the `USE_ADAPTER_NODE` switch and the `VERCEL_ANALYTICS_ID` define. Always use `adapterNode()` (default options: `out: 'build'`, `precompress: true`).
- `ui/package.json`: remove `@sveltejs/adapter-vercel`, `@vercel/analytics`, `@vercel/speed-insights`, and the related `overrides` (now in `pnpm-workspace.yaml`, story 03) together with their `//` comment.
- `ui/.env`: remove `USE_ADAPTER_NODE` and `PUBLIC_ENABLE_ANALYTICS`. `ui/Dockerfile` (story 05): remove the matching `ENV`/`ARG`.
- Delete `ui/vercel.json`, `ui/scripts/trigger-new-build.js`, the `ui/bump` file (a counter Vercel redeploys relied on; confirm it has no other use with `git log -p -- ui/bump`), and `.vercel` from `ui/.dockerignore`, `ui/.gitignore` and `ui/eslint.config.js` ignores.

**Analytics**

- Delete `ui/src/lib/components/shared/app/EnableAnalytics.svelte` and its use in `AppLayout.svelte` (`import` at line 20, `<EnableAnalytics />` at line 96).
- `ui/src/env.ts`: remove `PUBLIC_ENABLE_ANALYTICS`.

**Security headers (replacing `vercel.json`)**

- New `ui/src/hooks.server.ts` with a `handle` that sets these headers on every response that doesn't already have them, with the same values as `vercel.json`:
  - `Referrer-Policy: no-referrer`
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: DENY`
  - `X-XSS-Protection: 1; mode=block`
  - `Permissions-Policy: <exact string from vercel.json>`
- Put the values in a module (e.g. `src/lib/backend/http/securityHeaders.ts`) so they can be unit tested. `vercel.json` applied them to `/` only, and applying them everywhere is intended. CSP stays in `kit.csp` (`csp-config.js`). HSTS is set by nginx (story 09), because it belongs to the TLS endpoint.
- The `/api/vitals` rewrite is dropped (it only served Vercel Analytics).

**Client address and origin behind nginx**

- Nothing changes in code, but in `ui/README.md`, under a "Running the Docker image" section, document the adapter-node env the deploy sets: `ADDRESS_HEADER=X-Real-IP` (so `event.getClientAddress()` in `src/lib/backend/trpc/router.ts` keys the rate limiter on the real client), `PROTOCOL_HEADER=X-Forwarded-Proto`, `HOST_HEADER=X-Forwarded-Host`, `PORT`.

**Texts and tests**

- `Info.svelte`: remove the "Gehostet bei Vercel" row and `vercelUrl` (the version link itself is changed in story 07).
- `ui/playwright.config.ts`: remove the `x-vercel-skip-toolbar` header.
- `ui/README.md`: remove the Vercel deployment badge, point the Tests badge to the root repo's deploy workflow (story 09), and update the Storybook URL (story 06).

## Acceptance criteria

- [ ] `git grep -n -i vercel -- ui/` returns nothing except `CHANGELOG.md` history entries.
- [ ] Given `pnpm --filter ui build`, then the output is in `ui/build/` (adapter-node) with no `USE_ADAPTER_NODE` set.
- [ ] Given the built app (`node ui/build`), when requesting `/`, `/settings` and `/api/trpc/news.search?...`, then each response carries the five security headers with the values from the old `vercel.json`, and the existing CSP header is unchanged.
- [ ] Given a request with `X-Real-IP: 203.0.113.7` and `ADDRESS_HEADER=X-Real-IP`, when the embedding rate limit is hit, then it is counted per `203.0.113.7` (covered by a unit or integration test around the client-id function).
- [ ] Given the app in a browser, then no request goes to `/_vercel/*` or `va.vercel-scripts.com`, and Einstellungen → Info has no hosting row.
- [ ] `pnpm --filter ui lint`, `check`, `test:unit` and `storybook:build` pass, and the CSP hash check in CI stays green.
- [ ] A Playwright test (`ui/tests/`) checks the security headers on `/`.

## Technical notes

- `$app/env` / `defineEnvVars` (SvelteKit 3): removing a `static: true, public: true` var also removes its import sites. Search for `PUBLIC_ENABLE_ANALYTICS` across `ui/src` and `ui/.storybook`.
- `hooks.server.ts` doesn't exist yet. Keep `handle` minimal so 0005's MCP endpoint can add its own logic later with `sequence()`.
- Check that removing `EnableAnalytics.svelte` doesn't change `csp-script-hashes.js`. If it does, regenerate with `pnpm --filter ui generate:csp-script-hashes`.

## Testing

- Unit test for the header handle (Vitest, Node env, next to the module).
- Playwright header test, run locally against `node ui/build` with the devcontainer DB (`TEST_BASE_URL=http://localhost:3000`).

## Out of scope

- nginx headers (HSTS, `X-Robots-Tag` for previews) — story 09/10.
- Deleting the Vercel project — story 14.

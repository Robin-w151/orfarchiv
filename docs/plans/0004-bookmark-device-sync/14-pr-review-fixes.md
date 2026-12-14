# 14: PR review fixes

**Epic:** [0004 Bookmark device sync](README.md)
**Owner:** Claude
**Status:** Done
**Depends on:** 13
**Size:** M — many small refactors across the sync services and components, plus a wire format rename

## User story

As the maintainer, I want the sync code to follow the project's conventions and be easy to navigate, so that it can be merged and maintained like the rest of the app.

## Description

Follow-up fixes from the review of the `ui` PR ([#287](https://github.com/Robin-w151/orfarchiv-ui/pull/287)) and the SonarCloud findings on it.

- Structure `services/sync` into `transport/`, `protocol/`, `bookmarks/` and `testing/` folders. `syncClient` and `syncLink` stay at the root.
- Extract the duplicated `FakeSocket` test class into `testing/`.
- `syncSettings`: parse stored settings with an Effect schema, declare constants and run the sanitizing before the functions, use plain `update` calls, and add a short id to the "Gerät" fallback device name.
- `Sync.svelte`: own notification timeout constant for sync, one handler per confirmation, join handler without return value.
- `SyncSetup` validates the secret on blur and on submit itself.
- `SyncView`: the enabled state moves into its own component.
- Smaller component fixes: const object for the scanner state, header class constant in `SyncQrCode`, non-round copy button, status dot aligned with `h-lh`, web share support check in `utils/support.ts` shared with `ShareButton`.
- Error reasons and frame kinds use `as const` objects with PascalCase keys and values, without `Object.freeze`.
- Frame fields are written out: `version`, `messageId`, `sequence`. This changes the wire format. Sync is not released yet, so the protocol version stays at 1.
- Bookmark sync: `decodeStories` without a loop, a separate `isPeerOnline` lookup, merging moves into the bookmarks store, responses read the stories from the bookmarks store instead of a separate `getAll`.
- Sync client: `relayTransport` / `directTransport` naming, no empty string device name fallback.
- Crypto: AES-GCM algorithm as a constant.
- Session: `toSorted`, a queue of handler tasks instead of a `SessionEvent` union.
- Router: comment on the initiator election, `handleDirectEvent`, no non-null assertion.
- `close` / `closed` naming everywhere a sync object is shut down.
- SonarCloud: compare function for `sort()` in the settings page object, flatter fake camera, cleanups.

## Acceptance criteria

- [x] Every review comment on #287 is addressed in code or answered in its thread.
- [x] The SonarCloud quality gate passes on #287.
- [x] `lint`, `check`, `test:unit` and the sync e2e specs pass.

## Technical notes

- HKDF stays: the secret is a random UUIDv4 (122 bits), so key stretching with PBKDF2 adds latency without security gain.
- The session keeps one ordered queue for peer updates and frames: frame decryption is async, and separate subscriptions could re-add a peer that already left.
- `AlertBox` is not used in the QR scanner: it is built for full-page empty states.
- Reconnecting with an Effect schedule is a separate story ([15](15-effect-reconnect.md)).
- `syncFrames.ts` keeps `charCodeAt` in `splitUtf8`: `codePointAt` would break the high surrogate check (SonarCloud S7758, low impact, left open).
- Running `npm run check` regenerates the SvelteKit env modules without `PUBLIC_SYNC_RELAY_URL`, which hides the sync section in a running dev server until it is restarted.
- Commits in `ui`: `73d584c` (folders), `99b8418` (settings store), `a4ec9a3` (components), `e87aa26` (conventions and protocol), `3095a49` (bookmark sync), `1ec3c26` (SonarCloud).

## Out of scope

- Reconnect logic with Effect (story 15).

# 07: Relay client and presence

**Epic:** [0004 Bookmark device sync](README.md)
**Owner:** Claude
**Status:** Done
**Depends on:** 02, 03, 06
**Size:** M — connection lifecycle, encrypted message layer with chunking, and a presence store; several edge cases (reconnect, visibility, peer churn)

## User story

As a user, I want to see which of my other devices are online right now, so that I can choose one to pull bookmarks from.

## Description

**Connection lifecycle** (`SyncClient`, a single instance in the browser):

- Connects to `PUBLIC_SYNC_RELAY_URL` **only while the Synchronisierung section is open** (story 10), and only when all of these are true: the URL is set, `syncSettings.secret` is set, `document.visibilityState === 'visible'`, and `navigator.onLine`. Disconnects as soon as any of them becomes false, when the user leaves the section or the settings page, or when the secret changes (then reconnects with the new room). Outside the sync section, the app opens no sync connections at all.
- API: `syncClient.acquire()` returns a release function. The client connects while at least one holder exists, so the section can mount and unmount without races.
- A fresh `peerId` (22 chars, base64url of 16 random bytes) per connection.
- Reconnects with exponential backoff (1 s → 30 s, with jitter) after unexpected closes. After `RoomFull` or `UnsupportedVersion`, it doesn't reconnect and exposes the error state instead.

**Encrypted message layer** (inside the relay `payload`):

- Plaintext frame: JSON `{ v: 1, kind, msgId, seq, final, body }`, encrypted with the group key from story 06. Every frame is encrypted with the additional data `orfarchiv-sync/v1|<roomId>|<fromPeerId>|<toPeerId>` (UTF-8). The sender uses its own `peerId` and the target's. The receiver uses the relay envelope's `from` and its own `peerId`. A message whose JSON is larger than `SYNC_CHUNK_BYTES = 16_384` is split into chunks sharing a `msgId`, and the receiver reassembles them by `seq` until `final`. Incomplete messages are dropped after 30 s, and a reassembly buffer is capped at 5 MiB per peer.
- `kind`s defined here: `hello { deviceName, protocol: 1 }` and `bye`. Stories 08/09 add `signal` and `sync-request`/`sync-response`.
- The message layer sits behind a `SyncTransport` interface (`send(peerId, frame)` and an `onFrame` stream). This story implements `RelayTransport`, and story 08 adds `WebRtcTransport` behind the same interface.

**Presence:**

- On `peers` from the relay: send `hello` to every new peer and drop peers that left. A peer shows up as an online device only after its `hello` decrypts. Peers that can't be decrypted are ignored, so devices with a different key never appear.
- `syncPeers` store: `Array<{ peerId, deviceName, transport: 'relay' | 'direct', connectedSince }>`, sorted by name.
- `syncStatus` store: `Disabled | Connecting | Connected | Offline | Error(code)`, as an `as const` object.
- Answer an incoming `hello` from an unknown peer with your own `hello`, so both sides see each other even if the `peers` broadcasts arrive out of order.

**Security headers:** add the origin of `PUBLIC_SYNC_RELAY_URL` (e.g. `wss://relay.orfarchiv.news`) to `connect-src` in [ui/csp-config.js](../../../ui/csp-config.js), read from env at build time. Without it, the CSP blocks the WebSocket.

**Docker image:** the build stage of [ui/Dockerfile](../../../ui/Dockerfile) gets `ARG PUBLIC_SYNC_RELAY_URL=` / `ARG PUBLIC_SYNC_STUN_URL=` and `ENV PUBLIC_SYNC_RELAY_URL=$PUBLIC_SYNC_RELAY_URL` / `ENV PUBLIC_SYNC_STUN_URL=$PUBLIC_SYNC_STUN_URL` before `npm run build`. The `env.ts` schemas treat an empty string as unset (e.g. `Schema.optional` of a `Schema.String` that maps `""` → `undefined` before the URL check), so a build without the args hides the section instead of failing.

## Acceptance criteria

- [x] Given two browser contexts with the same secret and a local relay, when both open the app, then each shows the other's device name in `syncPeers` within 3 s.
- [x] Given a third context with a different secret, then it never appears in the first two contexts' lists (and vice versa).
- [x] Given no holder has called `acquire()` (the user never opens the sync section), then no WebSocket is opened.
- [x] Given the holder releases (the user leaves the section), then the socket closes within 1 s.
- [x] Given a connected device, when its tab is hidden, then the socket closes and the other device removes it from the list. When it becomes visible again, it reconnects and reappears.
- [x] Given the relay restarts, then clients reconnect with backoff and presence is restored without reloading.
- [x] Given a 100 KiB message, when sent through the message layer, then it is chunked, every relay frame is ≤ 64 KiB, and the receiver gets the original.
- [x] Given a frame that fails to decrypt, then it is dropped without throwing, and presence is unaffected.
- [x] Given `PUBLIC_SYNC_RELAY_URL` is unset, then no connection is attempted and `syncStatus` is `Disabled`.
- [x] The production build's CSP header contains the relay origin in `connect-src`.
- [x] Given `docker build --build-arg PUBLIC_SYNC_RELAY_URL=wss://relay.orfarchiv.news/ws .`, then the built app's CSP `connect-src` contains `wss://relay.orfarchiv.news` and the sync client is enabled.
- [x] Given `docker build .` without the args, then the build succeeds and `syncStatus` is `Disabled`.
- [x] Given a frame for B whose relay envelope `from` is changed to another peer C in the same room, then B fails to decrypt it and drops it.

## Technical notes

- Later changes: frames, session, relay transport and the connection lifecycle moved to `ui/src/lib/services/peer/` in [16](16-generic-peer-transport.md) (`peerFrames.ts`, `peerSession.ts`, `transport/relayTransport.ts`, `peerClient.ts`); `syncClient.ts` is now an adapter. Frame fields were renamed to `version`, `messageId`, `sequence` in [14](14-pr-review-fixes.md), the hello body became `{ protocol, metadata }` and `SYNC_*` transport constants became `PEER_*`. Reconnecting uses an Effect schedule since [15](15-effect-reconnect.md).
- New files under `ui/src/lib/services/sync/`: `syncClient.ts`, `relayTransport.ts`, `syncFrames.ts` (frame schema, chunk/reassemble, encrypt/decrypt via story 06), `syncTransport.ts` (interface). Stores in `ui/src/lib/stores/syncPeers.ts` / `syncStatus.ts`.
- Relay envelope: `#common/relay/relay.ts` from story 02. Bump the `src/lib/shared/common` submodule in `ui`.
- The client is a browser-only singleton (`if (browser)` guard as in [bookmarks.ts](../../../ui/src/lib/stores/bookmarks.ts)). It is **not** started from the root layout. Story 10's `Sync.svelte` calls `acquire()` on mount and the returned release on destroy. Until story 10 exists, tests call `acquire()` directly.
- CSP: [ui/csp-config.js](../../../ui/csp-config.js) is imported by [ui/vite.config.ts](../../../ui/vite.config.ts) after `dotenv.config()`. Turn it into a function of env, or append the origin in `vite.config.ts`.
- Declare `PUBLIC_SYNC_RELAY_URL` and `PUBLIC_SYNC_STUN_URL` in [ui/src/env.ts](../../../ui/src/env.ts) as `static: true, public: true`, optional (epic assumptions). Document `PUBLIC_SYNC_RELAY_URL=ws://localhost:3004/ws` for `.env.local` in the README env section. [ui/playwright.config.ts](../../../ui/playwright.config.ts) stays unchanged.
- Use RxJS (already a dependency) or Effect streams, consistent with the surrounding store code. Decide during implementation and keep to one.
- As built: RxJS for event streams (like `settings.ts`), Svelte stores for `syncPeers`/`syncStatus`, Effect only for crypto and schemas. Besides the listed files there is `syncSession.ts` (message layer + presence for one connection, testable with a fake transport); `syncClient.ts` owns the lifecycle and creates one `RelayTransport` + session per connection. `RelayTransport` is one socket without reconnect logic; reconnects live in `syncClient`. The client API is `acquire()`, `send(peerId, kind, body)` (resolves to `false` without a connection), `messages` (an RxJS stream of `{ from, kind, body }`, only from peers whose `hello` arrived) and the `status`/`peers` stores. `randomId()` (16 random bytes, base64url) lives in `syncCrypto.ts` and is used for `peerId` and `msgId`.
- As built: the frame `body` is always a string: the message body's JSON, split into UTF-8 chunks of at most `SYNC_CHUNK_BYTES` without splitting characters (a single-frame message carries the whole JSON). `kind` is any `[a-z][a-z0-9-]{0,31}`, so later stories add kinds without touching the schema. Reassembly drops a message 30 s after its last chunk, and counts body length plus 64 bytes per chunk against the 5 MiB per-peer cap. `hello` bodies are validated with `SyncDeviceName`; `protocol` must be a positive integer. A `bye` (sent best-effort within 250 ms before an intentional close) removes the peer at once. A device-name change sends a new `hello` to all peers.
- As built: `syncStatus` is a tagged object (`{ type: 'Disabled' | 'Connecting' | 'Connected' | 'Offline' } | { type: 'Error', code: 'RoomFull' | 'UnsupportedVersion' }`, types in `models/sync.ts`). `Disabled`: no relay URL, no secret or no holder. `Offline`: page hidden or `navigator.onLine` false. `Connecting`: until the first `peers` frame, and while waiting for a reconnect. The error stays until the secret changes or a condition goes false and back (e.g. hide/show, re-acquire). Backoff is `min(30 s, 1 s · 2^attempt)` with jitter between 50 % and 100 % of that value, reset after a successful join. `connectedSince` is epoch milliseconds.
- As built: `RelayTransport` paces sends to `SYNC_RELAY_SEND_RATE_PER_SECOND = 40` (token bucket below the relay's 50/s), so a large chunked message doesn't trigger `RateLimited`, and refuses relay frames larger than `RELAY_MAX_MESSAGE_BYTES`. `csp-config.js` now exports `createCspConfig(env)`; `vite.config.ts` passes `process.env`. The env schemas map `""` to `undefined`, then require `ws://`/`wss://` (relay) or `stun:`/`stuns:` (STUN) URLs.
- As built: the browser criteria were checked with a throwaway Playwright script (system Chromium) against the local relay and `npm run dev`, calling `acquire()` through a dynamic import of `syncClient.ts`. Hidden tabs were simulated by overriding `document.visibilityState` and dispatching `visibilitychange`, because headless Chromium can't hide a page. Chromium's offline emulation (`context.setOffline`) also blocks the WebSocket close frame, so the relay only notices that peer at its next ping; real offline devices behave the same way. Until story 10 imports `syncClient`, the client bundle doesn't contain it, so "the sync client is enabled" in the Docker image was checked through the inlined `PUBLIC_SYNC_RELAY_URL` value.

## Testing

- Unit: `syncFrames.spec.ts` (chunking with `it.each` sizes 0, 1 B, 16 KiB, 16 KiB+1, 1 MiB; reassembly out of order; timeout; cap).
- Unit: the presence reducer (peers + hello → list) with a fake transport.
- Unit: the frame layer's additional data, including a relabelled `from` that fails to decrypt.
- Manual: two tabs against a local relay (`PORT=3004`), see the epic assumptions. No e2e test in this story; e2e coverage for sync lives in stories 10 and 11.

## Out of scope

- WebRTC (story 08), bookmark transfer (story 09), visible UI (story 10).

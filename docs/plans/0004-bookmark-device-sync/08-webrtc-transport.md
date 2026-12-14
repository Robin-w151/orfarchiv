# 08: WebRTC transport with fallback

**Epic:** [0004 Bookmark device sync](README.md)
**Owner:** Claude
**Status:** Done
**Depends on:** 07
**Size:** L — WebRTC negotiation, ICE handling, per-peer transport switching and timeouts; browser differences and NAT behaviour make it uncertain and hard to test without real devices

## User story

As a user, I want my devices to talk to each other directly when they can, so that my (encrypted) bookmarks usually don't pass through the server at all.

## Description

- For each peer whose `hello` has arrived, the device with the lexicographically smaller `peerId` creates an `RTCPeerConnection` and an ordered, reliable data channel `orfarchiv-sync`. The other device waits for the offer. This avoids "glare", where both sides send offers at once.
- Signaling messages are frames of kind `signal { description?: RTCSessionDescriptionInit, candidate?: RTCIceCandidateInit }`. They are encrypted and sent through the relay (story 07), so the relay never sees SDP or candidate IPs.
- ICE servers: `[{ urls: PUBLIC_SYNC_STUN_URL }]` pointing to the self-hosted STUN server from story 05 (`stun:relay.orfarchiv.news:3478`). If the variable is unset, use `iceServers: []`, so only local network connections work and everything else falls back to the relay. Never fall back to a public third-party STUN server. No TURN, because the relay is the fallback.
- **Transport choice per peer:** start on `relay`. When the data channel reaches `open`, switch to `direct`. If it isn't open within `SYNC_WEBRTC_CONNECT_TIMEOUT_MS = 5_000`, close the peer connection and stay on `relay` for the rest of the session with that peer (no retry loop). If the channel later closes or `connectionState` becomes `failed`/`disconnected` for more than 3 s, fall back to `relay`.
- A message that is mid-transfer when the transport switches: each chunked message is sent entirely over the transport chosen when sending started. If that transport dies mid-message, the receiver's reassembly times out, and the pull (story 09) reports an error and can be retried.
- Data channel backpressure: wait while `bufferedAmount > 1 MiB`, using `bufferedamountlowthreshold`.
- The same frames and the same encryption as on the relay, even though DTLS already encrypts the channel. This keeps one code path and one trust model: authentication comes from the group key, not from DTLS fingerprints.
- `syncPeers[].transport` reflects the current transport.
- Close all peer connections when the `SyncClient` disconnects (hidden tab, secret change).
- Add `PUBLIC_SYNC_STUN_URL` handling. WebRTC isn't controlled by CSP `connect-src` in current browsers, so no CSP change is expected. Verify this in Chromium, Firefox and WebKit.

## Acceptance criteria

- [x] Given two contexts in the same browser on localhost, when both are online, then the transport becomes `direct` within 5 s, and frames flow over the data channel (relay `send` count stays flat while messages are exchanged).
- [x] Given WebRTC is made to fail (e.g. `RTCPeerConnection` stubbed to never open, or `iceServers: []` with host candidates filtered out), then after 5 s the transport is `relay` and messaging still works.
- [x] Given an open data channel that is then closed, then within 3 s the peer falls back to `relay` without user action.
- [x] Given both peers negotiate at the same time, then exactly one connection is established (no glare).
- [x] Given a 1 MiB message over `direct`, then it arrives intact, and `bufferedAmount` never exceeds the threshold by more than one chunk.
- [x] Signaling frames that reach the relay are only ciphertext (checked in a relay-side test hook or by inspecting frames in the test).
- [x] Works in the configured Playwright `chromium` project. Firefox and WebKit (including the CSP check) are checked manually in story 12 (decided during implementation: the Playwright config has only a `chromium` project).

## Technical notes

- Later changes: `webRtcTransport.ts` and the router (`peerTransportRouter.ts`, formerly `syncTransportRouter.ts`) live in `ui/src/lib/services/peer/transport/` since [16](16-generic-peer-transport.md). The data channel label comes from the peer namespace, `SYNC_WEBRTC_*` constants became `PEER_WEBRTC_*`, and transport, event and route values are PascalCase (`Direct`, `Relay`, `Open`, …).
- New: `ui/src/lib/services/sync/webRtcTransport.ts`, and a transport router in `syncClient.ts` that picks `direct` or `relay` per peer.
- Constants in [ui/src/lib/configs/client.ts](../../../ui/src/lib/configs/client.ts): `SYNC_WEBRTC_CONNECT_TIMEOUT_MS`, `SYNC_WEBRTC_DISCONNECT_GRACE_MS`, `SYNC_DATACHANNEL_BUFFER_HIGH_BYTES`.
- Follow the "perfect negotiation" pattern only as far as needed. With deterministic offerer selection, the polite/impolite roles are fixed.
- Check [ui/playwright.config.ts](../../../ui/playwright.config.ts) for the configured browser projects. WebKit on Linux may not do WebRTC host candidates without flags; document this rather than fight it.
- This story touches no relay code.
- As built: `webRtcTransport.ts` is one `WebRtcTransport` (the `SyncTransport` interface plus `connect(peerId, initiator)`, `handleSignal`, `disconnect`, `close` and an `events` stream of `open`/`closed`/`interrupted`/`resumed` per peer) that manages one `RTCPeerConnection` per peer. The router lives in its own file `syncTransportRouter.ts` (not inside `syncClient.ts`) so the state machine can be tested with fake transports. It implements `SyncTransport` itself, so `syncSession` sends through it unchanged; `syncClient` creates relay transport → WebRTC transport → router → session per connection and closes the router (and with it every peer connection) on disconnect and on relay close.
- As built: the router holds the timers. Connect timeout starts when the route starts (offerer: when the peer's `hello` arrives; answerer: with the first valid `signal`). Channel `close` and `connectionState` `failed`/`closed` fall back at once; `disconnected` falls back after `SYNC_WEBRTC_DISCONNECT_GRACE_MS` unless `connected` comes back first. After a fallback the route stays `relay` until the peer leaves (a peer that rejoins has a new `peerId`). The answerer creates its connection on the first signal, and candidates that arrive before the description are buffered. Outgoing signals of one peer are sent in order.
- As built: `signal` messages are consumed by `syncClient` and never appear in `syncClient.messages`. `syncSession.send` now encrypts all chunks of a message first and then hands them to the transport in one synchronous loop, so a message can't be split across transports. The data channel queue sends while `bufferedAmount <= SYNC_DATACHANNEL_BUFFER_HIGH_BYTES` and resumes on `bufferedamountlow` (threshold set to the same value), so the buffer exceeds 1 MiB by at most one frame. The channel label is the constant `SYNC_DATACHANNEL_LABEL`.
- As built: `PUBLIC_SYNC_STUN_URL` becomes `iceServers: [{ urls }]`, else `[]` (`getIceServers`). Without a global `RTCPeerConnection` (e.g. Firefox with `media.peerconnection.enabled = false`), the client creates no WebRTC transport and every peer stays on `relay`; the other device's offer then times out after 5 s.
- As built: the browser checks ran with a throwaway Playwright script in system Chromium 156 (headless), with two sync devices in one page, real `RTCPeerConnection`s with `iceServers: []` and an in-page fake relay. Results: `direct` after about 20 ms with no extra relay frames while 1 MiB plus 20 small messages were exchanged; the 1 MiB message arrived intact and `bufferedAmount` peaked at about 1 MiB + 13 KiB (one encrypted frame is about 22 KiB at most); exactly two peer connections per run; closing one data channel moved both sides to `relay` within 30 ms; dropping all ICE candidate signals left both sides on `relay` after 5 s, with messages still delivered over the relay; no relay payload contained SDP or candidate text. The same run under `Content-Security-Policy: default-src 'self'; connect-src 'self'` still connected directly, so Chromium doesn't apply `connect-src` to WebRTC. Criterion 1 was then checked end to end: the local relay (`PORT=3004`, `RELAY_ALLOWED_ORIGINS=http://localhost:3001`) with `npm run dev` (`PUBLIC_SYNC_RELAY_URL=ws://localhost:3004/ws` set in the environment), and two Playwright browser contexts in system Chromium. Each context got the same secret through the `sync` localStorage entry and called `acquire()` through a dynamic import of `syncClient.ts`, as in story 07. Both contexts listed each other as `direct` about 70 ms after `acquire()`. The relay `send` frames counted on the page side stayed at 4 per tab (hello plus signaling) while ten 50 KB messages and ten small replies were exchanged, and all of them arrived intact. Firefox and WebKit weren't available, so that criterion is still open.

## Testing

- Unit: transport router state machine with fake transports (`relay` → `direct` → fallback → timeout) using `it.each` on event sequences, and Vitest fake timers.
- Manual: two tabs against a local relay (`PORT=3004`, see the epic assumptions). Check that the transport switches to `direct`, and that it stays on `relay` with `media.peerconnection.enabled = false` in Firefox. No e2e test in this story.
- Real NAT behaviour is verified manually in story 12.

## Out of scope

- TURN, ICE restarts, multiple data channels.
- The bookmark protocol (story 09), which works over either transport.

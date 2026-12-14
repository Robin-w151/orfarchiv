# 15: Reconnect with Effect

**Epic:** [0004 Bookmark device sync](README.md)
**Owner:** Claude
**Status:** Done
**Depends on:** 16
**Size:** M — rewrites the connection lifecycle of the peer client; well covered by existing tests, but timing sensitive

## User story

As the maintainer, I want the relay reconnect logic expressed with Effect, so that backoff and jitter read as a schedule instead of hand-written state.

## Description

`peerClient.ts` (story 16) reconnects with a hand-written exponential backoff (`getReconnectDelay`, an attempt counter, a reconnect timer and a generation counter). Express the connection lifecycle as an Effect fiber instead:

1. Connect and wait until the relay sends the first peer list, retried with `Schedule.exponential(PEER_RECONNECT_MIN_DELAY_MS)`, `Schedule.jittered` and a cap at `PEER_RECONNECT_MAX_DELAY_MS` via `Schedule.modifyDelay`.
2. Wait until the connection closes. Stop on terminal errors (room full, unsupported version).
3. Repeat after a jittered `Schedule.spaced(PEER_RECONNECT_MIN_DELAY_MS)`, so the retry schedule starts over after every successful join.

`disconnect()` interrupts the fiber instead of bumping a generation counter.

## Acceptance criteria

- [x] Reconnect delays grow exponentially with jitter and are capped at `PEER_RECONNECT_MAX_DELAY_MS`.
- [x] The backoff starts over after a successful join.
- [x] Terminal relay errors stop reconnecting and show the error status.
- [x] Disabling sync, hiding the page or going offline cancels a pending reconnect.
- [x] Existing `syncClient.spec.ts` behaviour is kept; `lint`, `check`, `test:unit` and the sync e2e specs pass.

## Technical notes

- Effect 4.1.1 provides `Schedule.exponential`, `Schedule.jittered` and `Schedule.modifyDelay`. There is no `resetAfter`, hence the retry-inside-repeat structure.
- `Schedule.jittered` spreads delays between 80 % and 120 %, the current code between 50 % and 100 %.
- `services/ai/ai.ts` already uses `Schedule.exponential(...).pipe(Schedule.jittered)`.
- Implementation: each connection runs in a scope (`Effect.acquireRelease`), so closing, interrupting and relay closes share one release path (bye with timeout, then close router, relay transport and session). A close before the join fails with `PeerConnectionClosedError` and is retried; a terminal close carries a `code` and ends the fiber with the error status.
- Any other failure of the fiber (for example key derivation rejecting where `crypto.subtle` is unavailable) is logged and sets the status to `Disabled`; interruptions are ignored. Added after the PR review.
- The jitter is applied before the cap, so delays never exceed `PEER_RECONNECT_MAX_DELAY_MS`.
- Delays with no jitter: after a joined connection closes 1 s, then failed attempts 1 s, 2 s, 4 s, … capped at 30 s. Before, the first delay after a close was 0.5–1 s.
- The environment's `random` is provided as Effect's `Random` service, so tests control the jitter.
- Effect sleeps via the global `setTimeout`, so vitest fake timers work; its scheduler uses `setImmediate`, which the specs don't fake. No `TestClock` needed.
- Commit in `ui`: `c0e96eb`.

## Testing

- Adapt `syncClient.spec.ts` (which tests the lifecycle through the sync adapter) to the new timing. Check whether the Effect clock works with the fake timers used there, otherwise provide a `TestClock`.

## Out of scope

- WebRTC fallback timing.

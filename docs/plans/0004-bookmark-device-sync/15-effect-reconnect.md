# 15: Reconnect with Effect

**Epic:** [0004 Bookmark device sync](README.md)
**Owner:** Claude
**Status:** Todo
**Depends on:** 16
**Size:** M — rewrites the connection lifecycle of the peer client; well covered by existing tests, but timing sensitive

## User story

As the maintainer, I want the relay reconnect logic expressed with Effect, so that backoff and jitter read as a schedule instead of hand-written state.

## Description

`peerClient.ts` (story 16) reconnects with a hand-written exponential backoff (`getReconnectDelay`, an attempt counter, a reconnect timer and a generation counter). Express the connection lifecycle as an Effect fiber instead:

1. Connect and wait until the relay sends the first peer list, retried with `Schedule.exponential(PEER_RECONNECT_MIN_DELAY_MS)`, `Schedule.jittered` and a cap at `PEER_RECONNECT_MAX_DELAY_MS` via `Schedule.modifyDelay`.
2. Wait until the connection closes. Stop on terminal errors (room full, unsupported version).
3. Repeat, so the schedule starts over after every successful join.

`disconnect()` interrupts the fiber instead of bumping a generation counter.

## Acceptance criteria

- [ ] Reconnect delays grow exponentially with jitter and are capped at `PEER_RECONNECT_MAX_DELAY_MS`.
- [ ] The backoff starts over after a successful join.
- [ ] Terminal relay errors stop reconnecting and show the error status.
- [ ] Disabling sync, hiding the page or going offline cancels a pending reconnect.
- [ ] Existing `syncClient.spec.ts` behaviour is kept; `lint`, `check`, `test:unit` and the sync e2e specs pass.

## Technical notes

- Effect 4.1.1 provides `Schedule.exponential`, `Schedule.jittered` and `Schedule.modifyDelay`. There is no `resetAfter`, hence the retry-inside-repeat structure.
- `Schedule.jittered` spreads delays between 80 % and 120 %, the current code between 50 % and 100 %.
- `services/ai/ai.ts` already uses `Schedule.exponential(...).pipe(Schedule.jittered)`.

## Testing

- Adapt `syncClient.spec.ts` (which tests the lifecycle through the sync adapter) to the new timing. Check whether the Effect clock works with the fake timers used there, otherwise provide a `TestClock`.

## Out of scope

- WebRTC fallback timing.

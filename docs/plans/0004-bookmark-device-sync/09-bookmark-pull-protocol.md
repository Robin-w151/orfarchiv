# 09: Bookmark pull protocol

**Epic:** [0004 Bookmark device sync](README.md)
**Owner:** Claude
**Status:** Done
**Depends on:** 07
**Size:** M — request/response over the message layer, a pure merge function, Dexie writes in one transaction and notifications; clear rules, moderate test surface

## User story

As a user, I want to pull the bookmarks I don't have yet from another device, and have viewed status carried over, so that my reading list is the same everywhere without extra effort.

## Description

**Requester (`pullBookmarks(peerId)`):**

1. Sends `sync-request { requestId }` to the peer.
2. Waits for `sync-response { requestId, stories: Story[] }`. Chunking is handled by the frame layer. Timeout: 20 s after the last received chunk. A peer that leaves mid-transfer → error `PeerLeft`.
3. Decodes each item with the `Story` schema ([ui/src/lib/models/story.ts](../../../ui/src/lib/models/story.ts)). Invalid items are skipped and counted.
4. Merges with the local Dexie `stories` table in **one** `rw` transaction:
   - `id` not stored locally → insert `{ ...story, isBookmarked: 1, isViewed: story.isViewed === 1 ? 1 : 0 }`.
   - `id` stored locally, remote `isViewed === 1`, local `isViewed !== 1` → `modify({ isViewed: 1 })`.
   - anything else → no change. Viewed status never goes back to not viewed, and local title, URL and timestamp are never overwritten.
5. Returns `{ added, markedViewed, skippedInvalid }`.

`requestId` is 16 random bytes (base64url). The requester keeps only the `requestId` of the pull in progress. A `sync-response` with any other `requestId`, or arriving after the pull finished or timed out, is dropped.

The merge decision is a pure function, `planBookmarkMerge(local: Story[], remote: Story[]) → { toAdd, toMarkViewed }`, kept separate from Dexie so it can be unit tested.

**Source (responder):**

- Is only reachable while its Synchronisierung section is open (story 07 lifecycle). It answers every `sync-request` from a peer whose `hello` it has received, with its full `stories` table (`db.stories.toArray()`), and sends no other fields.
- Shows an info notification: "‹deviceName› hat deine Lesezeichen abgerufen", using the existing notifications store ([ui/src/lib/stores/notifications.ts](../../../ui/src/lib/stores/notifications.ts)). At most one notification per peer per 10 s.
- Runs at most one response per peer at a time. A repeated request while one is in progress is ignored.

**Requester feedback** (consumed by story 10): the `pullBookmarks` result or a tagged error (`Timeout`, `PeerLeft`, `TransferFailed`).

**Store API:** add `mergeFromRemote(stories)` to [ui/src/lib/stores/bookmarks.ts](../../../ui/src/lib/stores/bookmarks.ts), or a sibling in the sync service that uses the same `BookmarksDb`. Prefer exporting a function that uses the existing `db` instance over opening a second Dexie instance. `liveQuery` updates the UI automatically.

## Acceptance criteria

- [x] Given local `{A}` and remote `{A, B, C}`, when pulling, then local becomes `{A, B, C}`, and the result is `added: 2, markedViewed: 0`.
- [x] Given local A not viewed and remote A viewed, then local A becomes viewed (`markedViewed: 1`).
- [x] Given local A viewed and remote A not viewed, then local A stays viewed.
- [x] Given local A with title "X" and remote A with title "Y", then the local title stays "X".
- [x] Given remote bookmarks that the user deleted locally earlier, then they are added again (documented limitation, so a test pins this behaviour).
- [x] Given a remote list containing one malformed item, then the valid items are merged and `skippedInvalid: 1`.
- [x] Given identical lists, then the result is all zeros and nothing is written.
- [x] Given 2,000 remote bookmarks, then the pull finishes and the merge runs as a single Dexie transaction. A test with a failing write leaves the local table unchanged.
- [x] Given the source device receives a request, then it shows the "hat deine Lesezeichen abgerufen" notification with the requester's device name.
- [x] Given the source leaves mid-transfer, then the requester gets `PeerLeft` and the local table is unchanged.
- [x] Given a `sync-response` with an unknown or already-completed `requestId`, then it is ignored and nothing is merged.

## Technical notes

- New: `ui/src/lib/services/sync/bookmarkSync.ts` (protocol handlers + `planBookmarkMerge`). Register frame kinds `sync-request` / `sync-response` in `syncFrames.ts`.
- The `isBookmarked` / `isViewed` flags are numbers so IndexedDB can index them (see the comment in `story.ts`).
- Dexie: `db.transaction('rw', db.stories, async () => { await db.stories.bulkAdd(toAdd); await db.stories.where('id').anyOf(ids).modify({ isViewed: 1 }); })`.
- Payload size: about 300 B/story, so 2,000 stories ≈ 600 KB, which comes to about 40 chunks.
- Notification text in German. Keep the copy short, matching existing notifications.
- As built: `bookmarkSync.ts` holds `planBookmarkMerge`, `mergeBookmarks(db, stories)` (the Dexie transaction; it reads the local table inside the same `rw` transaction and skips both writes when the plan is empty), `decodeStories` and `createBookmarkSync({ client, readStories, mergeStories, notify })`, which answers `sync-request`s and exposes `pullBookmarks(peerId)`. The browser instance lives in `bookmarkSyncService.ts` (default export) and is wired to `syncClient`, the bookmarks store and the notifications store; it is a separate file because `bookmarks.ts` imports `mergeBookmarks` and the instance imports the store. The store gained `getAll()` and `mergeFromRemote(stories)`, both using the existing `db` instance.
- As built: `pullBookmarks` returns an `Effect` that succeeds with `{ added, markedViewed, skippedInvalid }` or fails with `BookmarkPullError` (in `errors/errors.ts`) whose `reason` is `Timeout`, `PeerLeft`, `TransferFailed` or `MergeFailed` (the Dexie transaction failed; the table is unchanged). `PeerLeft` also covers a peer that isn't in `syncPeers` when the pull starts (and a client disconnect, which empties the list). A second pull while one is in progress fails at once with `TransferFailed`, so only one `requestId` is ever pending. Duplicate remote ids are added once (viewed if any copy is viewed).
- As built: for the "20 s after the last chunk" timeout, `syncSession`/`syncClient` gained an `activity` stream (`{ from, kind }` for every decrypted frame from a peer whose `hello` arrived), and the requester restarts its timer on every `sync-response` chunk from the source. Constants `SYNC_PULL_TIMEOUT_MS = 20_000` and `SYNC_PULL_NOTIFICATION_INTERVAL_MS = 10_000` are in `configs/client.ts`. Request bodies must carry a 22-char base64url `requestId`, otherwise they are ignored. The notification is "Lesezeichen abgerufen" / "‹deviceName› hat deine Lesezeichen abgerufen." as an app notification with the bookmark notification timeout (5 s).
- As built (large pulls, measured with system Chromium against the local relay and `npm run dev`, two browser contexts, `RTCPeerConnection` removed to force the relay unless noted, realistic story rows of about 250 B): 2,000 stories (506 KB JSON) in 0.12 s; 3,000 stories (760 KB) in 0.30 s; 10,000 stories (2.5 MB, about 180 frames, limited by the 40 frames/s pacing) in 3.3 s; 3,000 stories over `direct` in 0.12 s. All pulls added every story, neither socket was terminated or reconnected (status stayed `Connected`), and the source showed the notification with the requester's device name.

## Testing

- `bookmarkSync.spec.ts`: an `it.each` table over `planBookmarkMerge` cases (the acceptance criteria above).
- A merge integration test against Dexie with `fake-indexeddb` (new dev dependency in `ui`, approved; pin the exact version, at least 48 h old).
- Large pulls over the relay (found in story 07): the relay transport sends at most 40 frames/s (`SYNC_RELAY_SEND_RATE_PER_SECOND`), so a message near the 5 MiB reassembly cap takes about 8 s, and the relay terminates receivers whose pending output exceeds 1 MiB (`DEFAULT_MAX_BUFFERED_BYTES` in `relay/src/server.ts`). Test a pull with a realistic large bookmark count (e.g. 3000 stories) through the local relay and check that it completes, how long it takes, and that the receiver isn't terminated. If it fails, report it instead of raising limits on your own.
- Manual: two tabs against a local relay (`PORT=3004`, see the epic assumptions). Seed bookmarks in tab B, call `pullBookmarks` from tab A's devtools console, and check A's bookmarks page. No e2e test in this story; story 10 covers the pull end to end through the button.

## Out of scope

- Push, two-way sync, deletion sync, selective import (epic non-goals).
- UI (story 10).

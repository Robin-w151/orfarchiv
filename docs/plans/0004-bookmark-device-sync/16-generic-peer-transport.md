# 16: Separate generic peer transport

**Epic:** [0004 Bookmark device sync](README.md)
**Owner:** Claude
**Status:** Done
**Depends on:** 14
**Size:** M — mostly moving and renaming code, plus splitting `syncClient` into a generic client and a sync adapter; changes the hello frame format

## User story

As the maintainer, I want the encrypted peer-to-peer transport separated from the bookmark sync, so that each part can be understood, tested and reused on its own.

## Description

Frames, encryption, sessions, the relay and WebRTC transports, the router and the connection lifecycle don't depend on bookmarks or sync settings. Move them into `services/peer/` and keep only sync-specific code in `services/sync/`.

`services/peer/`:

- `transport/`: `peerTransport.ts` (interface), `relayTransport.ts`, `webRtcTransport.ts`, `peerTransportRouter.ts`
- `protocol/`: `peerCrypto.ts` (key derivation, encryption, random ids), `peerFrames.ts` (frames, reassembly, control kinds), `peerSession.ts` (presence via hello/bye)
- `peerClient.ts`: connection lifecycle (acquire/release, visibility and online conditions, reconnect, relay errors)
- `testing/`: fakes for sockets and peer connections

`services/sync/`:

- `syncClient.ts`: adapter that feeds the sync settings into the peer client and maps peers to `SyncPeer` with a device name
- `syncSecret.ts`: secret validation and normalization (UUIDv4)
- `syncLink.ts`, `bookmarks/`: unchanged apart from imports; bookmark sync defines its own message kinds

Decoupling:

- The peer layer takes a `namespace` instead of reading sync config. The HKDF info strings, the additional data prefix and the data channel label are derived from it. With `orfarchiv-sync` they stay identical to today.
- Generic constants move to `PEER_*` in `configs/client.ts`; sync-specific ones stay `SYNC_*`.
- Peers carry opaque `metadata`, validated by a decoder the app passes in. The hello body becomes `{ protocol, metadata }`; sync sends `{ deviceName }`.
- Control kinds (`Hello`, `Bye`, `Signal`) belong to the peer layer; `SyncRequest`/`SyncResponse` move to bookmark sync.
- Generic models (`PeerKeys`, `PeerTransportType`, connection status and error codes) move to `models/peer.ts`; errors are renamed to `PeerDecryptError` and `PeerFrameDecodeError`.

## Acceptance criteria

- [x] Nothing in `services/peer/` imports from `services/sync/`, `models/sync.ts`, sync stores or `SYNC_*` config.
- [x] Pairing, presence, direct/relay transport and bookmark pulls work as before (unit and sync e2e specs pass).
- [x] `lint`, `check`, `test:unit` and the sync e2e specs pass.

## Technical notes

- `createSyncClient(environment)` keeps its interface, so `bookmarkSync`, the stores and the UI only change imports, and `syncClient.spec.ts` keeps testing the lifecycle through the adapter.
- The hello body changes, so devices on builds before and after this story don't see each other. Sync is unreleased, so the protocol version stays at 1.
- Story 15 builds on `peerClient.ts` instead of `syncClient.ts`.
- `PeerKeys` carries the namespace, so frames derive their additional data from the keys.
- The session sorts peers by id; the sync adapter sorts them by device name (`sortPeers`).
- `PeerTransportType` and the WebRTC event and route state values are PascalCase now (`Relay`, `Direct`, `Open`, …).
- Commit in `ui`: `91a900a`.

## Out of scope

- Reconnect with Effect (story 15).
- Publishing the peer layer as a separate package.

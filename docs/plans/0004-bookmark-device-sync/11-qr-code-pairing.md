# 11: QR code pairing

**Epic:** [0004 Bookmark device sync](README.md)
**Owner:** Claude
**Status:** Done
**Depends on:** 10
**Size:** M — QR rendering plus an in-app camera scanner, with a new dependency, a Permissions-Policy change and browser differences (`BarcodeDetector` support)

## User story

As a user, I want to show a QR code on one device and scan it with another, so that pairing phone↔phone or desktop↔phone takes seconds and also works for the installed iOS app.

## Description

**Show QR:**

- In the "Gerät hinzufügen" area of the sync section (story 10): button "QR-Code anzeigen" → `Modal` with the pairing link (`${origin}/settings#sync=<secret>`) as a QR code (SVG, error correction M, at least 240 px, white quiet zone, so it still scans in dark mode) and the caption "Mit dem anderen Gerät scannen".
- The QR is generated on the device. The secret is never sent to a QR service.

**Scan QR:**

- In both the "sync off" and "sync on" states: button "QR-Code scannen" → `Modal` with a live camera preview (`getUserMedia({ video: { facingMode: 'environment' } })`).
- Decoding uses `BarcodeDetector` (`formats: ['qr_code']`) where supported, otherwise a JS decoder fallback library.
- On the first decoded value: stop the camera, parse it with the fragment parser from story 10 (it must be a link with `#sync=` for **any** origin of this app, or a bare UUID), then go through the same confirmation flow as link pairing.
- A value that isn't a pairing code → inline hint "Kein ORF-Archiv-Code", and scanning continues.
- Errors: permission denied → "Kamerazugriff verweigert" with a hint to use the link or manual entry. No camera or `getUserMedia` unavailable → hide the scan button.
- Always stop all tracks when the modal closes, the page is hidden or the component is destroyed.

**Headers:**

- [ui/vercel.json](../../../ui/vercel.json) `Permissions-Policy`: change `camera=()` to `camera=(self)`. The Docker/node deployment sends no `Permissions-Policy` header (see the epic background), so the camera is allowed there by default; no change needed.
- CSP: `img-src` already allows `data:`, so the QR as inline SVG needs no change. If the decoder library uses a Web Worker or WASM, check `script-src` / `worker-src` and prefer a pure-JS build that needs no CSP change.

## Acceptance criteria

- [x] Given sync is on, when clicking "QR-Code anzeigen", then a QR code is shown that decodes to `https://<origin>/settings#sync=<secret>` (checked in a unit test by decoding the generated SVG/matrix).
- [x] Given the phone's camera app scans it, then the browser opens the settings page and the pairing dialog appears. Deferred to story 12 (needs a real device; decided during implementation).
- [x] Given the in-app scanner reads a valid code, then the camera stops and the pairing confirmation from story 10 appears.
- [x] Given a non-pairing QR code, then a hint is shown and scanning continues.
- [x] Given the camera permission is denied, then a clear message is shown and no error escapes to the console.
- [x] Given the modal is closed, then `MediaStreamTrack.readyState` is `ended` for all tracks.
- [x] The `Permissions-Policy` header contains `camera=(self)` on every route, and the camera stays blocked for third-party frames.
  - Verified on the branch's Vercel preview with curl (`/`, `/settings`, `/bookmarks`). The header rule's `source` was changed from `/` to `/(.*)`, because before that, production only sent the security headers on `/` (checked with curl). The production check after release moves to story 12.
- [x] `uqr` and `jsqr` are added as dependencies, pinned to exact versions, at least 48 h old (safe-chain), and the bundle size increase is reported (local build numbers in the Technical notes instead of a PR, decided during implementation).

## Technical notes

- **QR generation: `uqr`** (UnJS). Zero dependencies, ESM with TypeScript types, and it works without canvas or DOM. Use `encode(link, { ecc: 'M', border: 2 })` to get the module matrix and render it as one `<path>` in a Svelte `<svg>`. This avoids `{@html}` and stays inside the current CSP. Considered: `qrcode-generator` (older, CommonJS), `qrcode` (pulls in canvas/Node deps).
- **QR scanning: native `BarcodeDetector` first, `jsqr` as fallback.** `BarcodeDetector` is available in Chrome on Android and macOS, but not in Safari, Firefox or Chrome on Windows/Linux. So `jsqr` is the main path on iOS, which matters most here because of the PWA storage separation. `jsqr` is pure JS with no dependencies, decodes `ImageData` drawn from a `<canvas>` frame, and needs no worker or WASM, so no CSP change. It's stable but hasn't had a release in years. That's acceptable for a large, high-contrast QR code on a screen. Load it with `import()` only when `BarcodeDetector` is missing, so it stays out of the main bundle. Scan about 8 frames per second, downscaled to at most 640 px on the long side.
- Considered for scanning: the `barcode-detector` polyfill (backed by `zxing-wasm`; better on damaged or angled codes, but ~1 MB of WASM that loads from a CDN by default, which means CSP and self-hosting work), `qr-scanner` (worker-based, unmaintained), and `html5-qrcode` (heavy, ships its own UI). Switch to the `barcode-detector` polyfill only if story 12 shows `jsqr` failing on real devices.
- New: `ui/src/lib/components/settings/sync/SyncQrCode.svelte`, `SyncQrScanner.svelte`, `ui/src/lib/utils/qr.ts`.
- Install through `npm` in `ui` directly (not through `timeout`/`env` wrappers).
- As built: `uqr@0.1.3` (published 2026-04-03) and `jsqr@1.4.0` (published 2021-04-24) are runtime dependencies, pinned exactly; `jsqr` ships its own types. `ui/src/lib/utils/qr.ts` has `createQrCode(text)` (`encode(text, { ecc: 'M', border: 2 })`, rendered as one `<path>` of horizontal runs) and `createQrDecoder()` (`BarcodeDetector` if it supports `qr_code`, otherwise `import('jsqr')`). The scanner draws video frames to a canvas (≤ 640 px long side, every 125 ms) and passes the `ImageData` to the decoder.
- As built: the pairing-value parser is `parseSyncCode(value)` in `syncLink.ts`. It accepts a bare UUIDv4 (via `normalizeSecret`) or any `http:`/`https:` URL whose path is `/settings` (trailing slash allowed) and whose fragment has `sync=<valid secret>`, regardless of host, so production, `develop`, Vercel previews, Docker and localhost codes all work. Everything else (other paths, query instead of fragment, other schemes, invalid secrets) shows "Kein ORF-Archiv-Code". A scanned secret goes through the same `requestJoin` as link pairing ("Bereits verbunden" info or the join confirmation).
- As built: "QR-Code anzeigen" sits in `SyncPairing.svelte` next to "Link teilen" and opens `SyncQrCode.svelte` (white background, 256/320 px). The `qrCode` snippet placeholder from story 10 was replaced by this button. "QR-Code scannen" appears in `SyncSetup.svelte` (sync off) and `SyncPairing.svelte` (sync on). `Sync.svelte` shows it only if `getUserMedia` exists and `enumerateDevices()` lists a `videoinput`, and owns the `SyncQrScanner.svelte` modal. The scanner stops all tracks after a valid scan, on close, on destroy and when the page is hidden, and restarts the camera when the page becomes visible again (unless access was denied). Denied access (`NotAllowedError` / `SecurityError`) shows "Kamerazugriff verweigert"; other `getUserMedia` errors show "Kamera nicht verfügbar". Nothing is logged in either case.
- As built: `vercel.json` now has `camera=(self)`. Note that its header rule uses `"source": "/"`, which on Vercel matches only the root path, so `/settings` itself is served without these headers; the browser default for `camera` is also `self`, so third-party frames stay blocked either way. Not verified on a deployment.
- As built, bundle size (local `vite build`, Sonda report in `.sonda/`, numbers from source maps): `uqr` adds ≈ 10.2 KB minified / ≈ 3.8 KB gzip to the settings route chunk, plus ≈ 3.1 KB minified for the new components and `qr.ts`; nothing is added to the entry chunks. `jsqr` is a separate lazy chunk of ≈ 130 KB minified / ≈ 45.6 KB gzip, loaded only when the scanner runs without `BarcodeDetector`. The service worker precaches it like every other immutable chunk.
- As built, E2E: Playwright's camera is faked in the page (`tests/pages/settings.page.ts` `mockCamera`): `getUserMedia` returns a real `MediaStream` from `canvas.captureStream()` showing a QR code generated with `uqr`, so the real scanner and decoder run (Chromium on Linux has no `BarcodeDetector`, so this covers `jsqr`). This avoids a launch flag and a committed y4m file, and lets each test use its own secret.

## Testing

- Unit: QR round trip (generate → decode with the fallback decoder), pairing-value parser `it.each` (link, bare UUID, foreign URL, garbage).
- E2E: Chromium with `--use-fake-device-for-media-stream --use-file-for-fake-video-capture=<y4m with QR>` if practical. Otherwise mock `getUserMedia` / `BarcodeDetector` in the page, and leave real camera checks to story 12.
- Storybook: QR modal story.

## Out of scope

- Real-device scanning across phones (story 12).

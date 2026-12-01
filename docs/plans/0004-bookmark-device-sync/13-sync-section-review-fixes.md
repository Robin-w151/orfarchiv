# 13: Sync section review fixes

**Epic:** [0004 Bookmark device sync](README.md)
**Owner:** Claude
**Status:** Done
**Depends on:** 11
**Size:** S — layout and styling changes in the sync section plus one scroll lock bug fix

## User story

As a user, I want the Synchronisierung section to be laid out clearly and to keep working on mobile, so that pairing and managing devices feels finished.

## Description

Follow-up fixes from the device review in story 12.

Remarks:

- The "Online-Geräte" item contains the list of devices itself instead of separate items.
- The buttons in "Gerät hinzufügen" use a grid with equal-width buttons.
- The same button grid is used in "Schlüssel verwalten" and in the setup view.
- Only one button per group is a primary button. The others use the plain secondary style.
- "Neuen Schlüssel erstellen" in "Schlüssel verwalten" is a primary button.
- The Synchronisierung section is shown below "Darstellung", in the left column. Info moves to the right column below "Quellen".
- A green dot is shown next to "Verbunden".

Issues:

- The add key modal is too narrow on mobile.
- After confirming the pairing modal on iOS, the page can no longer be scrolled.

## Acceptance criteria

- [x] Given online devices, when opening Synchronisierung, then the devices are listed inside the "Online-Geräte" item.
- [x] Given "Gerät hinzufügen", "Schlüssel verwalten" and the setup view, then their buttons are laid out in a grid with equal widths, and each group has exactly one primary button.
- [x] Given "Schlüssel verwalten", then "Neuen Schlüssel erstellen" is the primary button.
- [x] Given the settings page, then Synchronisierung comes right after Darstellung.
- [x] Given a connected relay, then a green dot is shown next to "Verbunden".
- [x] Given a mobile viewport, when opening a sync dialog, then it uses the full available width.
- [x] Given a modal opened while another one closes, when both are closed, then the page can be scrolled again.

## Technical notes

- The scroll lock is counted (`ui/src/lib/utils/scrollLock.ts`), so overlapping modals only release it when the last one closes. `Modal.svelte` uses it instead of toggling `overflow` directly.
- Shared width and grid classes live in `ui/src/lib/components/settings/sync/syncStyles.ts`. The buttons keep the shared `primary` and `secondary` styles from `button.styles.ts`, with no sync-only variants.
- Commits in `ui`: `e02be78` (layout, scroll lock), `3107042` (button grid, primary actions), `984cb46` (plain secondary buttons), `fa9e5c8` (settings layout), `ed834fd` (section order test).

## Testing

- Unit: `scrollLock.spec.ts`.
- E2E: `sync.spec.ts` covers the device list inside "Online-Geräte", section order and scrolling after confirming the pairing modal.
- Storybook: sync stories updated.
- `lint`, `check` and `test:unit` pass in `ui`.

## Out of scope

- Re-running the full device test matrix (story 12).

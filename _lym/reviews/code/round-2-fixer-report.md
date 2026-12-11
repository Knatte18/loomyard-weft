---
dispositions:
  - id: F11
    disposition: fixed-differently
    reason: "The fixed-name fallback applies only in a process with an area token installed, and sits in OldPlaceTokenFiles, not oldPlaceTokenNames. Outside an area, a config directory that can be searched but not listed could hide an area-token directory that a tent opens by name, so the start is still refused there. The existing area row was corrected instead of adding a second row."
---

## Changes

F11, commits `29e658924` and `b6ee27dea`.

- `internal/githubclient/credentialdir.go`:
  - `OldPlaceTokenFiles` returns the `credentials.json` and `slack.json` paths when the listing fails with `fs.ErrPermission` inside a closed area.
  - `migrateCredentials` returns nil, before it creates anything, when the first listing fails with `fs.ErrPermission`, in or out of an area.
    The move cannot be keyed on the area token, since `installAreaSeams` calls `CredentialDir` before it installs one.
- Proposed change not made: returning the two fixed names from `oldPlaceTokenNames` everywhere.
  `probeScript` in `internal/tenting/tenting.go` probes only the paths it is given,
  so an unlisted `area-token-<key>` outside an area would go unprobed.
  Inside an area the tent runs within the area's own restriction, and `internal/areaengine/grants.yaml` grants only `machine.json` there.
- The review's two unverified facts:
  - A hub's grant list file can add a read grant on `{lym_config}` (the header of `grants.yaml`).
    The listing then succeeds and the fallback is not reached.
  - An area token directory for another hub key under a searchable, unlistable old place is covered by keeping the refusal outside an area.
- `internal/shuttleengine/tentcredentials.go`: the comments state the unlistable case.
- `_lym/landing/summary.md`: describes the unlistable old place; `lym loom validate-description` passes.
- Tests:
  - `TestCredentialDir_UnreadableOldPlace` (tier0) now expects `(newDir, nil)` outside a tent, an `fs.ErrPermission` error from `OldPlaceTokenFiles` outside an area, and the two fixed-name paths inside one.
    The first is a loosened check, recorded as a `Loosened-Check` trailer on `29e658924`.
  - `TestCheckStart_RefusesATentThatCanReadCredentials/AReadableAreaTokenRefusesTheLaunch` (tier1) now also makes the old place unlistable.
  - Red check, with both new branches removed: the first test failed on `CredentialDir` returning `ErrCredentialMigration` and on the in-area listing returning permission denied.
    The second failed with the "list the token files" refusal in place of the area token paths.
- Gate: `lym gate test --tier 0 --tier 1 ./internal/githubclient ./internal/shuttleengine` passed after the last edit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `tentCredentials.oldPlace` doc false inside an area: fixed.
- fix-code-consistency, LOW, stale failed-move example in the change description: fixed.
- fix-proposal, LOW, the skip is silent outside an area and its doc claimed nothing could be moved: fixed differently.
  The doc and the change description now say the old place is left as it is.
  The skip stays silent outside an area too, because the process cannot be told apart there at the first resolve; a tented start is still refused with the listing error.

## Disputed

## Deferred

## Rulings

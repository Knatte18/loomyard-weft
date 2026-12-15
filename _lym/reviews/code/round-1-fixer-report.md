---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposal stops with remove_stored whenever the installed server is absent or not the stored release's lym. A self-check fork showed that drops the earlier fallback for a damaged installed server, so the script also runs the previous server when the previous record names it, recording nothing. The rest is as proposed."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposal sets the previous-release record aside on every swap. It is set aside only when the swap overwrites it (the farm runs a release), since a swap of a server that runs as the previous binary keeps that record through store and a discard would delete it. The previous binary is set aside when the swap keeps the server's own binary, as proposed."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

# Fixer-report, round 1

## What changed

Each commit carries the ids it fixes.

- F1: `internal/farmserve/release.go` drops `asideReleasePattern`. `promotePrevious` makes its aside directory under `lymdirs.FarmUpdatePrefix`, which `removeUpdateLeftovers` sweeps.
- F2: the newer-serial rule now holds at three more points.
  - `releaseStore.store` refuses a release below the stored one's serial, through the new `storedAbove`.
  - `updater.swap` refuses it before any rename, unrecorded.
  - `connection.declinePush` runs the push checks again once the plugin tar arrived, from `takeReleasePush` and `receivePlugin`.
- F3: `heldFarm.releasePin` keeps the Hello's pin. `hub.repin` reports whether it sent the frame, and `repinHeld` then removes the mark when the Hello named the trusted key or no key.
- F4: `updater.blockBehindPending` adds a second holder of the pending release to `blocked`. `declinePush` answers it with the wording `begin` uses (`takenFromAnother`), and `giveUp` closes it.
- F5: the start script takes its cut-short path whenever the installed server is absent or not named by `release_manifest`.
  - It runs the previous server when `release_manifest` or `previous_manifest` names it and its probe passes.
  - Otherwise it stops through `remove_stored`.
  - The refuse-and-promote path needs `previous_manifest` to name the previous binary.
  - `startScriptRun`'s comment, `farmdoc.go` and `docs/gate-farm.md` say so.
- F6: `releaseStore.repin` signals its watchers.
  - A new `connection.followRecords` runs `judgeAgain` on each signal: a key that now differs is refused runs, and a connection refused for its key that now matches is closed.
  - `keyRefused` records the refusal under `c.mu`, and `takeReleaseHeld` stores the report before judging it so a repin in between is not missed.
- F7: `releaseStore.setAside` moves the earlier release's record and binary into a `FarmUpdatePrefix` directory under the release lock. `swap` puts them back on every failure and discards them once the store succeeded. It never moves a file over what stands at the place.
- F8: `hub.update` names the dev build to a farm that takes no releases, and sends nothing.
- F9: `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` first joins the second key's listener with the repin mark and no release. It asserts the stored release is gone and a joined receiver installs nothing, then restarts that listener holding R3. `joinHub`'s pairing hand-over is now `handPairing`.
- F10 to F12: the `PATTERN-lym-release.md` bullet, the three `lymdirs` comments and the `ProvisionState` comment are reworded as proposed. The `FarmUpdatePrefix` comment also names the previous server a swap sets aside.
- Docs: `internal/farmserve/doc.go`, `internal/farmlisten/doc.go` and the `receivePlugin` comment follow F2, F3, F4, F6, F7 and F8.

## Tests added or changed, each checked red

Each test was run under `lym gate test` with the code it covers broken, and failed. The code was then restored, and `git diff` was empty.

- `TestFarmReleaseRecords/AReleaseBelowTheStoredOneIsNotStored`: with the serial check off, `store()` returned no error and stored serial 20 over 30.
- `TestFarmReleaseRecords/ARepinRefusesTheOtherCallersOfTheOldKeyAndClosesThoseItRefused`: with `signal()` removed from `repin`, no refusal reached the caller of the old key.
- `TestACallerOfAnotherBuildIsGrantedNoRun/APushOfTheReleaseTakenFromAnotherCallerIsClosedOnceThatUpdateEnds`: with `blockBehindPending` off, the second caller was refused as not newer and never closed.
- `TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne/AnAskedRepinOfThePinnedKeyIsSentAndRemovesTheMark` and `.../AnAskedRepinOfAFarmThatNamedNoPinRemovesTheMark`: with the removal off, or limited to the pinned key, the mark stayed.
- `TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne/AFarmThatTakesNoReleasesIsSentNothingByADevBuild`: with the dev branch off, the build down cause never named a dev build.
- `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts`: with nothing set aside, the earlier record and binary were gone after the failed swap. Its failure is now a directory at the installed server's path instead of an absent own binary, so the swap passes its keep-own-binary step first.
- `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn`: with `repin` dropping nothing, the stored serial after the repin was 10, not 0.
- `TestStartScript/AStartWithNoInstalledServerRunsTheStoredReleasesLymAndRecordsNothing` and `.../AStartWithADamagedServerRunsThePreviousReleasesLymAndRecordsNothing`: with the old condition (first row) or without the previous record's manifest (second row), the start never connected.

No test assertion was loosened.

## Self-check

Three forks returned reports, saved as `round-1-fixer-report.lens-<lens>.md`. Each of the lines below is fixed as noted.

- fix-code-correctness, MEDIUM: F3's mark stays on a farm whose Hello named no pin. Fixed: the mark is removed for an empty Hello pin too, with a test row.
- fix-proposal, MEDIUM: the same finding. Merged with the one above.
- fix-code-correctness, LOW: a damaged installed server no longer falls back to the earlier release. Fixed: the script also runs the previous server named by the previous record, and the test is a two-row table. This made F5 fixed-differently.
- fix-code-consistency, LOW: `docs/gate-farm.md` lacked F5's new path. Fixed.
- fix-code-consistency, LOW: `internal/gatecli/farmdoc.go` lacked it too. Fixed.
- fix-code-consistency, LOW: the `receivePlugin` comment was stale after F2 and F4. Fixed.
- fix-code-consistency, LOW (outside its lens): `setAside`'s move-back could overwrite the server's own binary after a failed `restoreOwn`. Fixed: it leaves anything that stands at the place, and keeps the aside directory.
- fix-proposal, LOW: the `FarmUpdatePrefix` comment omitted the previous server. Fixed.

## Disputed

None.

## Deferred

None.

## Rulings

No ruling reached this round.

```yaml
lens: fix-code-correctness
outcome: reported
```

Lens: fix-code-correctness. I checked that the restored steps in `parentpush_integration_test.go` (commit `51ac32cfe`) run correctly and fail when the code they cover is broken.

- **LOW** — In `ADroppedLandingUnderANewerOneRefusesUntilRebasedAndARemovedPairIsNotRecordedAgain`, the check that the removed pair is not recorded again was never seen failing.
  - The check is `len(landings) != 1 || landings[0].Run != newer` after `RemovePair`.
  - The fixer's red check broke three things: `droppedRefusal`'s "rebase" wording, the owed hand-over in `dropLanding`, and the owed hand-over in `settleLandingOwedElsewhere`.
  - None of the three touches the guard that keeps a dropped run from being recorded again: `entry.Dropped[run] != ""` in `prepareParent` (`internal/runpusher/parent.go:189`), and its twin in `unrecordedBlockers`.
  - Evidence from the red-check run: line 400 failed on "rebaze"; line 413 failed on "rebaze" too, so it never reached the landings check below it.
  - The check itself looks sound: with the guard removed, the removed run's landing commit would be recorded or refused again, and the length check would catch that.
  - What's missing is the failing run that shows it.
  - Fix: break `parent.go:189` alone, run that step through the gate, see it fail, then restore.

Everything else holds:
- The `dropped`/`newer`, `moved`, `later` and `retaken` slugs don't collide with other runs in the flow.
- The ledger state each restored step leaves behind is cleared before any later step checks `Ahead()`: the `four` step and the unrecorded-landing step each delete the ledger.
- The full flow passed green.
- The other three restored steps each failed on their own break.

Calls made:
1. Grep for `Dropped` in `pairteardown` and `runpusher/parent.go`: my context lacked the code path behind "a removed pair is not recorded again".

I created no throwaway repositories.

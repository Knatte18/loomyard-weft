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
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## What changed

Commit `6997c9704` (F1–F7, one group: they share `judgesnapshot.go`, its test and `doc.go`):

- F1: `judgeAskCopies` exempts only asks seeded `judgeAskSeed(spawnID)`, with the spawn id read from the session mark through `ReadRecords`; an empty id exempts nothing.
  The fixture now writes a `scope.json` holding spawn `spawn-1`, so the existing judge-ask rows use the session's own seed.
  New row `JudgeAskOfAnotherSpawnIsNamed`.
  The doc comments, `doc.go` and the description's design bullet say "the session's own spawn".
- F2: an earlier ask whose Number moved, or two asks sharing a Number, exempt nothing, checked before report paths are collected.
  New rows `JudgeAskRenumberedIsNamed` and `JudgeAskSharingAReviewAsksNumberIsNamed`.
- F3: an undecodable record or snapshot copy returns no exemption instead of an error, so `checkoutChanges` names the file with its restore way forward.
  New row `UndecodableAskRecordIsNamed`.
- F4: new row `JudgeAskAnsweredBesideAnEarlierReviewAskIsNoChange`.
- F5: new helper `snapshotAskRecord` falls back to `d.FileAt(snapshotHead, ...)` when the snapshot has no copy.
  `FileAt` takes an anchor-relative path (`fabricengine.AnchoredFileAt` scopes it by `AnchorRel`), so the path is built from `lymdirs` names rather than the worktree-relative `recordRel`.
  New row `SnapshotWithoutAnAskCopyReadsTheRecordAtItsHead`.
  The `verify_test.go` fixture's `FileAt` answers its fake `records-*` heads as not found, since the commit-store fake errors on a head it does not hold.
- F6: `sameAskBesidesReportDirectory` compares asks with each `Report` reduced to its base name.
  New row `ReviewAskReportMovedBesideAJudgeAskIsNoChange`.
- F7: `doc.go` snapshot line, exemption line and bound reworded.

Commit `a2a09a91f` (F8): `JudgeParent` doc in `deps.go`.

Commit `9fadeb89c` (self-check): broke five comment lines under the 120-character limit and added the report-directory bound to `doc.go`.

Gate repair: the gate refused the round for comment lines that wrapped mid-sentence.
Every comment the round added in `doc.go` and `judgesnapshot.go` is now one sentence per line, with no clause wrapped onto the next line.
The package still passes at tier0 (623 passed, 4 skipped, 0 failed), and the repair is its own commit.

The change description (`_lym/landing/summary.md`) is updated to match and passes `lym loom validate-description`.

Red-checks, each run with `lym gate test ./internal/driftengine -- -run TestJudgeSnapshot`, code restored afterwards and `git diff` empty:

- Seed check broadened to the prefix: `JudgeAskOfAnotherSpawnIsNamed` failed (`Changes() = []; want [...]`).
- Number checks disabled: `JudgeAskRenumberedIsNamed` and `JudgeAskSharingAReviewAsksNumberIsNamed` failed.
- Undecodable copy returned as an error: `UndecodableAskRecordIsNamed` failed with the decode error.
- Report-directory normalisation removed: `ReviewAskReportMovedBesideAJudgeAskIsNoChange` failed.
- Snapshot ask copy not written: `JudgeAskAnsweredBesideAnEarlierReviewAskIsNoChange` failed (and `SnapshotWithoutAnAskCopyReadsTheRecordAtItsHead` errored on its removal of the missing copy).
- `FileAt` fallback disabled: `SnapshotWithoutAnAskCopyReadsTheRecordAtItsHead` failed.

The full `driftengine` package passes at tier0 (623 passed, 4 skipped, 0 failed).

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: five added comment lines over the 120-character limit; fixed (`9fadeb89c`).
- fix-proposal, LOW: the report-directory change from F6 was missing from the stated bound; fixed (`doc.go` and the description).
- fix-proposal, LOW: the same over-long comment lines; duplicate of the consistency finding, fixed with it.
- fix-affected-set: no findings; F2, F3, F5 and F6 left unchecked, having no set premise.

## Disputed

None.

## Deferred

None.

## Rulings

None.

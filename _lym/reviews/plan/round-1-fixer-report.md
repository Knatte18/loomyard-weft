---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Added stopEnding and dropped the six helper Edit targets as proposed. The proposed mapping named no transient kind and lost the log fields some stuck calls carry, so the card also says how a transient or fail Stop ends and that a caller logging a field keeps calling stuck."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "As proposed, with applyKeepsRecord added to the answers a kept row sets; the row TheChangeRecordStands makes its record stand with it (internal/fabriccli/anchor_test.go:809-812)."
  - id: F5
    disposition: fixed-differently
    reason: "As proposed, with finalize_integration_test.go added to the tests the always-alive store is kept for, since its newFinalizeAt builds on NewTestDeps."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "As proposed, and card 23 also lists pattern/PATTERN-single-repo-hub.md, which names TestUpstreamSHA and TestRemoteFetchRefspecs; its renames apply only to tests the card deletes."
  - id: F9
    disposition: fixed-differently
    reason: "The three push tests stay unfolded and card 17 keeps the moveTrackingRef lines, as proposed. Leaving push_test.go's builders and featureClone in place was not done: it breaks D5's one rig, and the commit does not change those builders (compared against the main checkout's files). The builders move onto the rig and the kept tests change only their builder calls."
  - id: F10
    disposition: ruling
    reason: "Parent ruling: per-file accounting comes at run time from the report; no card changes."
  - id: F11
    disposition: ruling
    reason: "Parent ruling: the redundancy re-run is dropped from cards 20 to 23."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Plan fix, round 1

`lym loom validate-plan` answers `ok: true` after the last edit, with informational findings only.

## What changed

- Card 2: new `stopEnding` target and its mapping bullet; the six ending helpers left the Edit list (F1).
- Cards 8, 14, 16 and 18: each creates its own `tier1` flow file (F2).
- Card 8: the `TaskHead` citation is `readMergeBefore`, called from `mergeParent` (F13).
- Card 11: which function keeps which early return (F12).
- Card 13: `RemoveRequest` is staged over `remover.run`'s reads, with a row for each of the three choices (F6).
- Card 14 and card 22 step 1: the mark steps name their parent shapes, and the mark test is deleted only when every shape is a step (F7).
- Cards 18 and 23: retry stays in `pushretry_integration_test.go`, and card 18 says this departs from D6's step list (F3).
- Card 20: the always-alive store stays under `newTestDeps` for the kept tests (F5).
- Cards 21 and 23: the `pattern` entries that name deleted tests are edited; card 21 also edits the `followup.go` comment (F8, F14).
- Card 22 step 2: the kept rows set the failure or standing record they need (F4).
- Cards 17 and 23 and the overview: the `7fb00112a` overlap (F9).
- Cards 20 to 23 and the overview: no second redundancy run (F11).

F3's unverified fact was read: `gogit_test.go` and `pushretry_integration_test.go` are the package-`gitrepo` test files with `tier1` tests.

The decision record's added entry leaves the push tests `7fb00112a` changed to the push flow's fold.
That commit reaches the branch only at Finalize, after the cut cards, so the plan keeps those tests unfolded.

## Self-check

- fix-consistency, MEDIUM, card 18 drops D6's retry step without saying so: fixed.
- fix-consistency, MEDIUM, card 23 leaves builders against D5: fixed.
- fix-consistency, LOW, `stopEnding` loses log fields: fixed.
- fix-consistency, LOW, card 23 step 7 renames a holder unconditionally: fixed.
- fix-consistency, LOW, stale scope sentences and ImpactSummaries in cards 21 and 23: fixed.
- fix-claims, MEDIUM, kept tests call builders card 23 replaces: fixed differently, by moving every builder and changing only the kept tests' builder calls.
- fix-claims, LOW, `stopEnding` loses log fields: fixed.
- fix-claims, LOW, `applyKeepsRecord` missing from card 22: fixed.
- fix-proposal, MEDIUM, leaving the builders breaks D5: fixed.
- fix-proposal, MEDIUM, `TestOwnBranchPlumbing` cannot stay as it is: fixed.
- fix-proposal, LOW, no fold is left for the changed push tests: disputed, `every fix worse`.
  Folding them before the merge deletes or rewrites what `7fb00112a` changes (`internal/gitrepo/push_test.go:128`, `internal/gitrepo/push_destination_integration_test.go:104`, `internal/gitrepo/ownbranch_integration_test.go:24`), which is the conflict F9 names.
  The departure is stated above, as the finding asks.
- fix-affected-set, MEDIUM, card 23 cannot be carried out and may drop `branchSHA`: fixed.
- fix-affected-set, LOW, `finalize_integration_test.go` missing from the store's kept tests: fixed.

## Disputed

None of the review's findings.

## Deferred

None.

## Handed to the parent

None.

## Rulings

- F10 asks the parent to choose where per-file deletion accounting comes from.
  The ruling keeps it at run time from the report, in the figures file's `## Deleted tests`.
  No card changed.
- F11 asks the parent to choose on the second redundancy run.
  The ruling drops it.
  Removed the re-run from the cut cards' `## Deleted tests` steps and from the overview's deletion decision.

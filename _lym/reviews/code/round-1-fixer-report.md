---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The net shrink is reached, but not by the whole proposed list. Item (3) was undone after the self-check: the UnderivableName flow rows assert that the rule lists no action, which the Cause rows do not, so both stay. Several further cuts were also restored because nothing else held their assertion."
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
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Fixer report, round 1

## Size of the test code

`git diff --numstat 4dc99a25dc5d3e8dbaaab97f2df61598be5462c6..HEAD` over `*_test.go` and `internal/testkit/`, net lines:

| Set | Before | After |
|---|---|---|
| all | +1401 | -6 |
| `fabricengine`, `fabriccore`, `fabriccli`, `testkit` | +530 | -686 |
| the same with `internal/ideengine` | +1353 | -54 |

All three are negative, as F1's `fix` asks.
The first and third are small: a reading of "barely shrinks" in the added entry could still raise them.
Going further would cut assertions that nothing else holds, which the self-check showed this round had already done in places.

## Changes

- F6, F10, F11: one commit each (`8bcb8cc08`, `43a710a82`, `2a3628e2e`).
- F1, F2, F3, F4, F5, F7, F8, F9: one group, `357410ad6`.
- Self-check fixes: `2d734dc97`.
- Gate findings: `c45b5bd5a` rewrites two wrapped test comments, in `clone_adopt_test.go` and `unwire_test.go`, as one sentence per line.
- F2: `createHub` refuses a hub that appeared during the probes, through `readStandingHub`, which `readHub` shares. No test covers this late refusal; the review asked for none.
- F3: rows in `TestCloneHub_OneURLRefusals`, `TestCloneHub_ShortnameRecordLifecycle` and `TestCloneOneURL_JoinsTheNamespacedHub`.
- F4: `TestAddRollback_KeepsARecordsBranchThatStood`.
- F5: one stop table in `TestAdd_AdoptOnly`, which also took the archive-tag subtest.
- F7: `assertFoldersAndNoPortals` after the successful checkout.
- F8, F9: `HubWorkWayForward` lost its unused parameter; `IsEarlierLayoutLockFile` replaces the engine function.

The commit messages carry the `Loosened-Check` lines.
Some lines in `357410ad6` name checks that `2d734dc97` restored; the tree is what holds.

The gate ran green on `fabriccore`, `fabricengine`, `ideengine`, `fabriccli` and `cmd/lym` at tier0 and tier1 after the self-check fixes.
After the comment-only change for the gate findings it ran green on `fabricengine` at tier0.

## Red checks

Each was run with its code broken, failed, and the code was restored.

- Supplied-shortname rows (three sites), with the grammar check dropped: the clone succeeded or answered the differing-shortname refusal.
- `ResetWithDisagreeingShortnameKeepsHub` and the `other` join case, with the differing-shortname refusal dropped: no refusal.
- `TestAddRollback_KeepsARecordsBranchThatStood`, with the rollback deleting the branch: the ref was gone.
- `TestAdd_AdoptOnly` stop table, with untyped errors: all four rows failed. With a records directory made on a not-live stop: the creates-nothing check failed.
- `TestAdd_AdoptOnly` tracked-dirt row, with an adopt-only add reading the source: dirty-source refusal. Reuse case, with the marker removed: failed.
- `TestAdd_AdoptOnly` records-held way forward and `TestAdd_AdoptLocal` branch-exists text, with the texts changed: failed.
- `TestUnwire_RemovesOnDiskJunctionsIncludingStale`, with the weft marker removed, then with a weft commit: failed each time.
- `TestFabricVerbsRegenerateHubWorkspace` checkout subtest, with a wrong prime folder path: failed.
- `TestReconcile_ScratchLink` tracked case, with the tracked read answering false: the directory was adopted.
- `TestWireJunctions_ScratchLink/AbsentRootLinked`, with a root link and exclude line written at a subpath anchor: failed.
- `TestAdd_DropsStaleTrackingRef`, with the code-side drop off: the ref stayed.
- `TestAdd_WarpLeftoverRefusedAtPreflight`, with the judge's error ignored: the add succeeded.
- `TestAdd_FromParentPair` parent rows, with the parent refusals not returned: failed.
- `TestCheckout_RefusesAnotherAnchor` guard cases, with the marker and move-record stops not recorded: failed.
- `TestCloneFlow` underivable-name flow rows, with that stop removed: failed.
- `TestResetHub_RemovesARealHub`, with an absent target an error: failed.

Assertions kept unchanged were not red-checked.

## Self-check

- fix-code-correctness, MEDIUM, code-side stale tracking drop unguarded: fixed-differently (the records case now plants and asserts both sides).
- fix-code-correctness, MEDIUM, warp leftover refusal unguarded: fixed.
- fix-code-correctness, MEDIUM, stop table asserts less than it replaced: fixed-differently (creates-nothing on the two rows whose setup leaves nothing standing).
- fix-consistency, MEDIUM, subpath anchor root unasserted: fixed.
- fix-consistency, LOW, stale shortname test header: fixed.
- fix-consistency, LOW, leftover helper parts: fixed-differently (the restored warp test uses the helper's return; the other two were removed).
- fix-proposal, MEDIUM, parent refusals unguarded on a hub: fixed.
- fix-proposal, MEDIUM, checkout guard reads unguarded: fixed.
- fix-proposal, LOW, underivable-name flow rows were no duplicates: fixed.
- fix-affected-set, MEDIUM, records-held way forward unasserted: fixed.
- fix-affected-set, LOW, test doc comment claims each refusal: fixed-differently (the cases are back, so it holds).
- fix-affected-set, LOW, absent-hub reset unasserted: fixed-differently (an assertion in `TestResetHub_RemovesARealHub`).

## Disputed

None.

## Deferred

None.

## Rulings

None.

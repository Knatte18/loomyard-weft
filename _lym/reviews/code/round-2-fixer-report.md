---
dispositions:
  - id: F1
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The proposed list omitted one process-global: the APauseHolds row installs the pause gate through PassingPauseGateForTest (export_test.go, pauserecord.InstallGate). The comment names it beside the four the fix key lists."
---

# Fixer report, round 2

## What changed

**F1.** Over `internal/fabricengine`, `internal/fabriccore` and `internal/fabriccli`, the `_test.go` files of the range now add 2649 lines and remove 2685.
The margin is 36 lines.
The first commit's message lists each cut test with what holds its rule, and has the `Loosened-Check` lines.

- The `fix` key's unverified fact, that the named places reach a net cut: they do not alone.
  The cuts also reach the merge crucible, recovery, target, record, sibling and midmerge files, and the takeover, hand-over, discard and task-patch tests.
- Step 2: `mergestagetracked_integration_test.go` is deleted; its two assertions are in `TestMergeLifecycle_Snapshot/StageAndContinue`.
- Step 3: `writeHandOverMark` is deleted, and `fabricengine.WriteHandOverMark` is called.
- Step 1 yielded little: only near-duplicate rows of `TestMergeRecord` and `TestUnifyConflictPaths` went from `internal/fabriccore`.
  The flow tables are kept whole.
- `ResetMergeSidesForTest` is deleted with its only caller.

Two points where the first commit's message is wrong or overtaken; history is not rewritten:

- `TestFabric_MergeInOnly/AfterTaskCommit` and its `Loosened-Check` line: the task-commit assertion is back in `TestFabric_MergeInOnly`.
- The holders it names for `ALocalTipOriginLacksIsArchivedAndPushedBeforeTheReset` did not assert the pair's unpushed code commit being moved off.
  `AParentRecordsCommitOriginLacksIsArchivedAndKeptAcrossTheRetry` now does.

Coverage that is thinner after the cuts, for the next reader:

- The merge conclude's adoption and the foreign-state refusal are each driven on a real hub through fewer verbs than before.
  The rules stay in the core tables.
- The record's deletion after an adopted conclude is no longer asserted on a real hub; the core row `TheCorrespondenceIsWrittenBeforeTheDelete` holds the rule.

**F11.** The comment above `TestTakeOverRun` names the run-records paths, the run locks, the two package hooks and the pause gate.
A later commit rewrote two of its lines, which wrapped one sentence at a comma, as one sentence per line.

Verification: `lym gate test --tier 0 --tier 1 ./internal/fabricengine ./internal/fabriccore` passed after the self-check changes (tier0 1475 passed, tier1 1535 passed, none failed).
After the comment rewrite, the same tiers on `./internal/fabricengine` passed (tier0 733 passed, tier1 1535 passed, none failed).
No `internal/fabriccli` file changed.

The cuts had also left `mergein_recovery_integration_test.go` ending in a blank line, which `TestGofmt_ModuleFilesAreFormatted` refused.
A later commit formats it.
After that commit, `lym gate test --tier 0 --tier 1 --guards ./internal/fabricengine ./internal/fabriccore` passed, guard runs included.

## Self-check

- fix-affected-set, MEDIUM, the comment omits the pause gate: fixed as proposed.
- fix-consistency, LOW, the task-patch file header disagrees with the cut test: fixed differently, by restoring the false verdict, which makes the header true again.
- fix-consistency, LOW, `TestMerge_DirtyWeftDoesNotHalt` kept the numbering of its deleted twin: fixed as proposed.
- fix-proposal, MEDIUM, the comment omits the pause gate: duplicate of the affected-set finding.
- fix-proposal, MEDIUM, no test left for the lifecycle verbs' foreign-state error or `MergeInProgress` over foreign state: fixed as proposed, in `TestMidMerge_ForeignState_EverySideAndShape`.
- fix-code-correctness, MEDIUM, the foreign-state mapping in `mergelifecycle.go` lost its only test: duplicate of the finding above.
- fix-code-correctness, MEDIUM, `TestFabric_MergeInOnly` asserts only `true`: fixed as proposed.
- fix-code-correctness, LOW, the takeover's local-tip drop is untested on a diverged pair: fixed differently, with an assertion in the parent-commit row, since the proposal named no change.

## Disputed

## Deferred

## Rulings

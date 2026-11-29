# Fabric core: merge, mid-merge, hand-over, takeover, integrate, task patch and discard move to the core

All execution batches of the plan recorded `done`, at head `b2541a9d24c46398a2b55522626dcd8150785110`.
The batches moved the rules of these concerns into `internal/fabriccore`, with `internal/fabricengine` keeping the reads, locks, destructive guards, error types and mutation records, as the plan lays out.

No batch's digest lists a pattern departure or a rename off the plan.
The scope guard's deviations are the files changed outside a batch's own targets, listed per batch below; they are informational.

## 01-takeover-status-bytes-test

Pins the takeover write's status file bytes in the shed module, adds fabric's takeover entry, takeover decoder and status lock seam, and moves the takeover-stop judgement into the core.

- Scope guard deviations: `internal/fabricengine/takeover.go`, `internal/shedengine/takeoverrun_integration_test.go`
- Pattern departures: none
- Renames: none

## 04-takeover-shed-cut

Cuts fabric's shed imports from the takeover and status reads and moves their shed tests to the shed module.

- Scope guard deviations: `docs/research/no-fake-other-modules/fabric-batten.md`, `internal/fabricengine/rejectedtakeover_integration_test.go`, `internal/fabricengine/takeover.go`, `internal/fabricengine/takeoverrun_integration_test.go`, `internal/pairteardown/handover.go`
- Pattern departures: none
- Renames: none

## 05-takeover-write-rule

Runs `TakeOverRun`, the takeover entry's landing and `HandOverTips` as core rules with action lists.

- Scope guard deviations: `internal/fabriccore/action.go`, `internal/fabriccore/handover.go`, `internal/fabriccore/takeover.go`, `internal/fabriccore/takeover_test.go`, `internal/fabricengine/handover.go`, `internal/fabricengine/takeoverwrite.go`
- Pattern departures: none
- Renames: none

## 07-integrate-rule

Moves the weft integration's replay decisions and conflict text, the patch skip list and the merge-in-only test into the core, and runs `DiscardTaskBranch` as core rules.

- Scope guard deviations: `internal/fabriccore/integrate.go`, `internal/fabricengine/archive.go`, `internal/fabricengine/remoteteardown.go`, `internal/fabricengine/taskbranchdiscard.go`
- Pattern departures: none
- Renames: none

## 09-merge-rules

Moves the merge reasons, record, freshness, sync, conclude checks and path mapping into the core.

- Scope guard deviations: `internal/fabriccore/merge.go`, `internal/fabricengine/mergecrucible_integration_test.go`, `internal/fabricengine/mergeguards.go`, `internal/fabricengine/mergein_recovery_integration_test.go`
- Pattern departures: none
- Renames: none

## 10-merge-in-rule

Runs `MergeIn`, `MergeInAt` and `Merge` as core rules with an action list.

- Scope guard deviations: `internal/fabriccore/mergeflow.go`, `internal/fabricengine/merge.go`, `internal/fabricengine/mergeguards.go`, `internal/fabricengine/mergelifecycle.go`, `internal/fabricengine/mergepaths.go`
- Pattern departures: none
- Renames: none

## 11-merge-lifecycle-rule

Runs the continue, abort and staging verbs as core rules and moves the mid-merge answers.

- Scope guard deviations: `internal/fabriccore/merge.go`, `internal/fabriccore/mergeflow.go`, `internal/fabriccore/mergeflow_test.go`, `internal/fabricengine/merge.go`, `internal/fabricengine/mergeguards.go`, `internal/fabricengine/mergelifecycle.go`
- Pattern departures: none
- Renames: none

---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Carried the warning through SetStatusReleasingProject instead of SetStatus, since `lym board set-status` (boardcli/cli.go) and the web server's setStatus (boardserve/write.go) call SetStatusReleasingProject and no CLI verb or web route calls SetStatus. Left FileFrontTask unchanged: its one caller, fronttask.File (fronttask/fronttask.go:202), discards the returned entry and returns only an error to adoptcli, so a returned warning would reach no output; the log line still carries it. Added RemoveTaskReporting beside RemoveTask, as UpsertTaskReporting stands beside UpsertTask, instead of changing RemoveTask's signature, which its fronttask seam and its test callers read as a plain error."
  - id: F2
    disposition: fixed
---

# Fixer report — code round 1

## Changes

Commit `9c8f2e083` fixes F1 and F2 together, since both change `internal/boardengine/board.go`.

- **F1** (fixed differently, see the frontmatter reason):
  - `boardCriticalSection` now returns `(any, string, error)` and passes the render warning through; every caller takes the new value.
  - `SetStatusReleasingProject` returns `([]string, string, error)`.
  - New `RemoveTaskReporting` returns the warning; `RemoveTask` delegates to it.
  - `RenameResult` and `PruneResult` carry `RenderWarning`. A dry-run prune writes nothing, so its warning is empty.
  - The board CLI's `set-status`, `remove`, `rename` and `prune` print the warning under the envelope's `warning` key through `outputOkWithNoticeAndWarning`, and each verb's Long help names it. On a rename's `*DecisionRecordError` path the warning joins the error envelope's fields. `outputSuccessWithNotice` lost its last caller and was deleted.
  - The web server's `setStatus` returns the warning, and `applyWrite`'s default branch (release, draft, undraft) takes it as the write's warning. The `boardserve/doc.go` line now says every write that lands answers its warnings.
  - The `boardengine/doc.go` and `boardcli/doc.go` lines that list the writes are updated.
  - Test: `stepRenderFailureWarning` in `internal/boardcli/cli_test.go` gained rows for set-status, remove, rename and prune.
- **F2** (fixed): the `MergeTasks` and `UpsertTasksBatch` doc comments now say the report also carries the warning of a render that failed after the save.

Red-check: I broke `boardCriticalSection` so it returned `""` as the warning, then ran `TestCLI` in tier 1. `TestCLI/RenderFailureWarning/set-status`, `/remove`, `/rename` and `/prune` failed, and the earlier rows passed. I restored the code, and `git status` showed a clean tree.

Commit `465d9dd95` carries the self-check fixes listed below.

Gate: tier 0 on `./internal/boardengine ./internal/boardcli ./internal/boardserve` passed, with 16 tier-1 tests skipped. Tier 1 on the same three packages passed with nothing skipped. Both ran after the last commit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM: `lym board queue` (`MoveInQueue`) and `lym board intake import` (`ImportIssue`) still dropped the warning. **Fixed:** `MoveInQueue` returns it and `ImportResult` carries `RenderWarning`. Both verbs print it under `warning`, and their Long help and `boardcli/doc.go` name it.
- fix-code-consistency, LOW: the phrase "the status set" in `boardengine/doc.go` did not say which status write carries the warning. **Fixed:** the line now names each write by its method.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

The board writes no CLI verb or web route reports still drop the warning, and their callers print no envelope: `SetStatus`, `SetRunStatus`, `MakeSketch`, `StoreDecisionRecord`, `FileRaddle`, `EndRaddleEntry`, `EndBeam` and `FileFrontTask`. The log line still records the warning for each of them.

## Rulings

None.

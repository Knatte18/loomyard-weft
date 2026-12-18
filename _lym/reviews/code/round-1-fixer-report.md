---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The pause's already_idle reading was not used: it also counts finished, dead and unknown sessions, so a run between steps would read as quiet. The fix reads shuttle's session states and counts only an asking session or a turn end with no output file, and only for a request that sets the new QuietAtQuestion flag, which `fabric remove` sets."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed sentence says the owned-process end ends the holder, which does not hold for an unknown holder. The comment says the holder is left to the owned-process and loop ends."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed one-line replacement dropped what force and rerun do and that a detached child runs the remote steps; the comment states them."
---

## Changes

- F1:
  - New `internal/pairteardown/atquestion.go` reads whether the pair's agents are idle at a question.
    At least one must be, and every other agent must be dead, or be a loom driver that has parked or waits on background work.
  - `driverChecksSkipped` and the run-lock holder rule use that reading when `Request.QuietAtQuestion` is set.
    `lym reed down` passes it unset.
  - The `fabric remove` help, the package doc and `_lym/landing/summary.md` say the same.
  - Tests: rows in `TestTeardown_CallSequence`, `TestAwaitRunLockOrPass` and `TestRemover`, plus `TestAllAtQuestion` and `TestNewReadsAnAgentRunAtAQuestion`.
- F2:
  - A `RemoveDiscardingTaskBranch` subtest in `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown`.
  - Two rows in `TestRemoval` and one in `TestFailedTeardownSteps`.
- F3, F4: comments in `internal/pairteardown/skip.go`, and the `awaitOrPass` field comment in `teardown.go`.
- F5: the `cancelReport.ArchiveTags` comment.
- F6: the `RemoveDiscardingTaskBranch` comment.

### Red checks

Each of these failed with its code broken, and the code was restored afterwards:

- `TestAllAtQuestion`: `allAtQuestion` returning false, and the waiting-driver case removed.
- `TestTeardown_CallSequence`: the at-question skip removed, and the request flag not passed to the run-lock wait.
- `TestAwaitRunLockOrPass`: the at-question pass removed, and the flag ignored.
- `TestNewReadsAnAgentRunAtAQuestion`: `New` wiring a reading that is always false.
- `TestRemover`: `fabric remove` leaving the flag unset.
- `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown`: the child's discard disabled.
- `TestRemoval`: the job's `DiscardTask` always false.
  The row for a removal without remote asserts the flag is absent, so that break does not fail it.
- `TestFailedTeardownSteps`: the discard step disabled.

## Self-check

- fix-code-correctness, MEDIUM, the at-question holder pass ignored the request flag: fixed.
- fix-code-correctness, MEDIUM, an LLM loom driver kept the pair from reading as quiet: fixed.
- fix-code-correctness, LOW, the production wiring was untested: fixed.
- fix-code-consistency, MEDIUM, the `fabric remove` help was stale: fixed.
- fix-code-consistency, LOW, the `awaitOrPass` field comment was stale: fixed.
- fix-code-consistency, LOW, the `remover.run` comment omitted the new skip: fixed.
- fix-proposal, MEDIUM, the same ungated holder pass as the first line: fixed.
- fix-proposal, LOW, the F3 sentence claimed the holder is always ended: fixed differently.
- fix-proposal, LOW, the F6 rewrite dropped facts: fixed differently.

## Not covered

No live-hub check of `fabric remove` over a run waiting at a question was run.
The summary's "To check by hand" section covers it.

## Disputed

## Deferred

## Handed to the parent

## Rulings

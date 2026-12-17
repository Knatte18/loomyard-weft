---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The ended context is read before the exit error as proposed, with two changes to the proposed answer. A read row answers way forward re-run, since it has no write that may have landed. A child that never started (ProcessState nil) keeps the failed-run answer, since nothing was asked to end."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed check that out does not open with the JSON error envelope was not made: the child's own refusal is that same envelope. The step pins the child's text `drift: this worktree has no run status`, which the seeded run answers only after the caller check."
---

## Changes

- F1, `internal/sandboxhub/runner.go`: `Run` answers an error that names the ended context.
  The decision is in `childStatus`, and `TestChildStatus` pins it.
  Red-checked: with the branch taken only on a nil run error, `WriteThatExitedCleanlyAfterTheSignal` and `ReadThatWasAskedToEnd` failed.
  `internal/sandboxhub/doc.go`, `internal/strandbroker/handlereffects.go` and `pattern/PATTERN-strand-broker.md` state the error.
- F2, `docs/overview.md`: both broker verb lists name `broker-sandbox`.
- F3, `internal/creelcli/smoke_broker_sandbox_test.go`: the drift defer subtest asserts the child's refusal, and the run seed it no longer needs is gone.
  Red-checked at tier2: with `callerBy` no longer permitting a sandbox caller for `defer`, `ADriftDeferOfASandboxRunPassesItsCallerCheck` failed on `drift defer refused: the caller`.
- Outside the findings, in the same smoke flow, which did not pass at tier2 as reviewed:
  the board upsert payload lacked the type label the board requires,
  and the pusher that write starts was left running, so the flow now kills it on cleanup.
  The sandbox subtests pass at tier2 with both changes.

## Self-check

- fix-code-correctness, LOW, a never-started child is reported as asked to end: fixed.
- fix-code-correctness, LOW, no test holds the context branch: fixed.
- fix-code-correctness, remark outside its lens, the run seed no longer affects the drift defer assertion: fixed.
- fix-code-consistency, LOW, sibling descriptions promise status and outputs for every run: fixed.
- fix-proposal, LOW, a never-started child is reported as asked to end: fixed, merged with the first line.
- fix-proposal, remark outside its scope, `afterAcceptWayForward` says a sandbox row's child runs on to its end:
  not changed, since it speaks of an exchange past the keep-warm cap, which the fix does not reach.

## Disputed

## Deferred

## Rulings

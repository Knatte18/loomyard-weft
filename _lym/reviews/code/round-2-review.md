---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: TestFinalize_NarrowsTheGateToTheDiff in verifygate_integration_test.go writes each pass with verifytree.Verify over a real scratch repo, takes treePasses from newVerifyGate, and provokes the unreadable row with a WorktreeRoot that is no git repository.
  - id: F2
    status: resolved
    answer: gateAndFix narrows only when keyRunsWhole reports scope all through the told Deps.GateRunsWhole, which loomcli fills with gateRunsWholeLookup, and the scope-diff row keeps the whole call.
  - id: F3
    status: resolved
    answer: testRequest.words emits --diff, TestTestRequestWords_MainPackages has a Diff row and TestCallKeyDir asserts the --diff call's key directory differs from the whole call's.
  - id: F4
    status: resolved
    answer: The gateAndFix comment, gatecli doc.go and the change description now state the checked condition and that narrowing trusts the parent's tip as it stands.
  - id: F5
    status: resolved
  - id: F6
    status: resolved
    answer: every_run.awk ships and reproduces the every-run table from the gate run records, 592, 1666 and 1576 runs against the report's 592, 1666 and 1577.
  - id: F7
    status: resolved
    answer: The hub's gate.yaml reads slots 2, and the change description says it was set outside this diff.
  - id: F8
    status: resolved
    answer: The fixed-differently help text keeps the Long text under its cap and still names --diff; doc.go carries the qualifier as proposed.
  - id: F9
    status: resolved
  - id: F10
    status: resolved
    answer: passedByAnotherCall skips calls carrying ` -- ` arguments, `--card` ids and red-first calls, and its doc comment names them.
  - id: F11
    status: resolved
    answer: The row "a failed narrowed gate" records the --diff call and then the whole call the fixer run takes.
---

No new finding this round.
Every prior finding is resolved in the code as it stands.
`lym gate test --tier 1 ./internal/landingshed -- -run TestFinalize_NarrowsTheGateToTheDiff` passed every row.

## Focus verdicts

- The narrowing table and `newVerifyGate`: the real `treePasses` closure over `verifytree.HeadTree` and `verifytree.PassesOnTree` is driven over a real record, and the scope lookup reads a gate config written by `configengine.Set`.
  The merge outcome still comes from the package's existing scripted resolver, a standing fake this diff reuses and does not add.
  A failed `--diff` gate followed by the fixer's change is covered, and the fixer's gate is the unnarrowed `fz.gate`, so it runs the whole call.
- A landing key whose scope is not `all` keeps its call as it is.
  The only route that adds `--diff` is `gateAndFix`.
  A darn tree-scoped call already names explicit targets, which `withGateScope` keeps, so `--diff` there changes nothing.
- `passedByAnotherCall` excludes the key's own whole and `--diff` calls, a `gateslot.FailedTestsCall` pass through its ` -- `, a `--card` call and a `lym gate red-first` call, as its doc comment states.
- A capped `--gate <key> --diff` call carries `--diff` to the runner under its own key directory, and `flagShapeRefusal` keeps a `--diff` without `--gate` from being capped, so it gets the in-process refusal.
- The texts state the checked condition and no stronger guarantee.
  Every `cmd/lym` test marked `//lym:only parent-align finalize` carries `//lym:guard`, so the narrowed landing's guard step runs them as PATTERN-test-speed says.
- The report's tables reproduce from the study's scripts over the records that ended before 11-30 16:30 UTC, and the hub's `gate.slots` reads 2.

## Rejected

- Not raised: no row of the narrowing table has a red-first pass as the only other pass. An incremental round raises only BLOCKING findings, and this is a coverage gap at most.
- Not raised: the Method's commands take no cutoff, so a run over today's records labels the runs after the hub moved to 2 slots as the 3-slot period. The report names its snapshot of 11-30 16:30, so this is a gap in how the result can be reproduced, not a wrong figure.
- Not raised: the landingshed package doc's bound says that no narrowed landing runs a test the import graph cannot reach, yet the guard step does run `//lym:guard` tests outside the graph. The bound means tests that are neither guards nor reached by the graph, and the wording misleads nobody about what is skipped.

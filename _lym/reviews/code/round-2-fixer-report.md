---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer report, code round 2

Both findings are fixed through the review's choice B.
**The decision record's `Added after Discussion` entry is therefore not met in two places:**

- It asks for a test of the `unrecordedOpenIssues` filter.
  Nothing tests that filter now.
- It asks for the `dobbyengine` intake seam tests to move onto the real `beamcli` wiring wherever the seam is not GitHub.
  None moved.

## Changes

- F1 (commit a3735cd25):
  - The hand-written `hubissues.IssueRead` block and the `unrecordedIssues` assertion are gone from `internal/beamcli/dobbyintake_integration_test.go`.
  - `unrecordedIssues` is folded back, and `internal/beamcli/dobbyintake.go` equals its merge-base text.
  - The test also drops the import that folded issue #8 into a note, which only the removed assertion read.
  - The `List` row of `docs/research/no-fake-other-modules/mail-board.md` no longer says the board filter is driven.
  - `_lym/landing/summary.md` drops the `dobbyintake.go` bullet and the filter claims, and says the filter stays untested and why.
  - The commit carries a `Loosened-Check` line.
  - Choice A's unverified fact, read: a `ghrec` scenario's `run` takes a `*pullrequest.Client` (`internal/testkit/ghrec/scenarios_test.go`), so the harness records no `hubissues` read as it stands.
    A new recording also needs a run against real GitHub.
- F2 (commits a3735cd25 and adb1b1906):
  - The `intakeHarness` closures row of `mail-board.md` and the harness bullet of `_lym/landing/summary.md` name the exported `dobbyengine.Run` as the route, in place of the claim about a new tick entry.
  - Both say what some cases need besides: the listing for a case whose tick starts an agent, and a recorded LLM session for a case that runs one.
  - Choice A was not built.
    The wired `List` reads real GitHub (`internal/beamcli/dobbyintake.go`), no recording of GitHub's issue answers exists, and the wired shuttle runs a real agent session (`battencli.IntakeShuttle`).
    Whether the cases that need neither can run through `dobbyengine.Run` in a `beamcli` test was not established.

`lym loom validate-description` passes.
`lym gate test --tier 1 ./internal/beamcli` passed (341 passed, 0 failed) on the code of a3735cd25; adb1b1906 changes a document only.
No test was added and no assertion was added, changed or moved, so nothing needed a red check.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM (the decision record's ask is unmet and the report has to name it): fixed as proposed, named at the top of this report.
- fix-proposal, MEDIUM (the same unmet ask): merged with the fix-consistency finding, fixed as proposed.
- fix-proposal, LOW (the text overstates which agent cases need recorded issue answers): fixed as proposed (adb1b1906 and `_lym/landing/summary.md`).
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

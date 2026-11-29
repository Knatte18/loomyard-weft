---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The positional read resets its whole block at each package result line again, which is neither proposed option. Resetting only crashed and summarized would still credit another package's header to the next FAIL line, and would drop the bare FAIL that the earlier interleave row relied on. Interleaved gate logs now go through the failure report, and go test without a report prints one package after another."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The stand-in embeds a nil Git and panics on any call, instead of a hand-written t.Errorf method per interface method. It fails the test on the same condition and needs no change when Git gains a method."
---

# Round 1 fixer report

## What changed

- **F1, F2** (`fb0f5a81e`): `gateslot.ReportedFailures` reads the failed tests (full subtest path), the packages failed outside any test and their output lines from the failure report.
  `ParseVerifyRun` takes identities from it, and keeps the positional read for output with no report or with a report that may leave a failure out.
  The positional read resets at `ok` and `?` lines again.
  The inline comment F2 quoted is gone.
  The unverified fact in F1 holds: the report line carries the full subtest path (`failedRun.reportLines` prints `pkg test`, and `internal/gatecli/counters_test.go` pins `TestA/sub`).
- **F3** (`583bf88d4`): the first branch of the fix applies, since the report now fills `Tail`.
  Added a `TestVerifyFailureFindings` row with an interleaved log and updated the `failuresSection` comment. `outputAboveHeader` is unchanged.
- **F4**: rewrote `_lym/landing/summary.md` with `**Blast radius:** verify`; `lym loom validate-description` passes.
- **F5** (`671da46c0`): the fixture holds `unreachableGit`, and `TestFailBatch_RecordsSuspectBlobs` sets `Git` back to nil.
  `fakeGit` cannot serve: it is in package `websterengine_test`.
- **Self-check** (`7d6876267`): a cut report's package keeps its other failing tests; doc comments corrected.
- **Comment lint repair** (last commit): split an over-long line in the `ReportedFailures` comment and rewrote two wrapped sentences in the `ParseVerifyRun` comment. No code changed.

`lym loom lint-comments` passes, and the tests of the affected packages pass at tier0 after the repair.
`websterengine` and `loomshed` pass at tier1.
Tier1 ran before the self-check commit, which changed only the parser, comments and a tier0 row.

## Self-check

- fix-code-correctness, MEDIUM (crashed or stopped binary beside a named test loses its package identity): deferred, see below. The doc comments now state it.
- fix-code-correctness, LOW (report-derived `Tail` holds the first lines): fixed differently. The `Tail` field comment says so; the lines the report keeps are unchanged.
- fix-consistency, MEDIUM (`Tail` contract): fixed differently, as the line above.
- fix-consistency, LOW ("The rest of output" wording): fixed as proposed in substance.
- fix-consistency, LOW (Open risks omits the cut-report loss): fixed differently. The loss itself is removed.
- fix-proposal, BLOCKING (cut report drops a partly named package's other tests): fixed.
- fix-proposal, MEDIUM (crashed binary loses its package identity): deferred, merged with the first line.
- fix-proposal, MEDIUM (first 8 report lines replace the output that held the assertion): fixed differently. Documented in the `Tail` comment and Open risks.
  F1 asks for the report's lines, and keeping more or later lines changes the report's own line budget (`failureLines`, `failureReportLines`).
- fix-affected-set, LOW (`ReportedFailures` comment overclaims): fixed.

## Disputed

## Deferred, with reason

- A package whose test binary crashed or was stopped after one of its tests failed gets no package identity from a log with a report.
  The report names no package beside a failed test (`observePackageOutcome` in `internal/gatecli/counters.go`).
  The positional read cannot supply it safely: on an interleaved log it adds package identities for healthy summaries.
  Closing it means changing what the report lists.
  That also changes which arrivals rerun failed tests alone, since `gateslot.FailedTests` refuses a report with a package line.
  That is a tradeoff for the parent.
  The test identity still names the package, so the run stays red and the fixer is still pointed there.

## Rulings

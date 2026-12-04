# Probe a failed landing batch with its failed tests before whole verifies

A landing batch whose chain fails its gate is bisected over prefixes of the chain while the parent lock is held.
Each prefix ran the whole gate, so a deterministic failure cost one more whole verify per bisection step before the culprit's fixer could start.
In the case that prompted this, the chain's whole verify failed after ten minutes,
its failed tests failed again alone in fifteen seconds,
and the bisection then ran the whole verify on the leader's own prefix for another ten minutes, to the same failure, before it freed the lock.

## What changes

- `bisectBatch` takes a probe from the chain's failed result: the run of its failed Go tests alone, rendered by `gateslot.FailedTestsCall` from the failure report.
  `gateChainCommit` runs that probe on each prefix first.
  When the tests fail again, the prefix fails on the probe's result and log, and its whole gate does not run.
  When they pass, or the probe ends without a judged failure (a timeout, a crash, a shell that could not start, budget findings alone), the prefix runs its whole gate as before.
  The first gate of the whole chain takes no probe.
- The same-head flaky rerun runs only the failed tests alone.
  A failure whose tests cannot be run alone, such as one naming a test that is not Go, is now judged as it stands, with no rerun;
  before, it reran the whole verify on the same head.
  With no whole rerun left, the gate never records a pass of its own call during a rerun, so the `dropPass` seam that removed that record is gone.
- The package doc of `internal/landingshed` and the bisection bullet of `pattern/PATTERN-landing.md` state the probe.

## Design decisions

- A prefix that passes the probe still runs its whole gate: a prefix that lands needs a whole pass, and the probe covers only the chain's failed tests.
- The probe is taken once, from the chain's result after its flaky rerun, so it names only the failures that repeated.
  A failed result whose report cannot be run test by test, such as a build or vet failure, gives no probe, and every prefix runs its whole gate.
- A prefix whose probe fails gets that probe's result as its failure, so the culprit's fixer is handed the probe's log, which names exactly the repeated tests.
- Running `cmd/lym`'s whole-repository guards in a task's own diff-scoped checks is not part of this change.
  `PATTERN-test-speed` keeps them at landing to spare every task check a `cmd/lym` test-binary build.
  The tier rule that failed in that case already has a per-file lint step, `tiers`, that a key of `gate.gates` can list;
  the template keeps it off by default, since it fails every Go test file of a repository that does not select tiers through `tiergate`.

## Tests

- `TestVerifyGate_RepeatsFailure` pins which probe results count as a repeat, that the probe runs at the gate's site, and that a gate with no command runs none.
- `TestFailedTestsProbe_RunsOnlyNamedGoTests` pins the probe taken from a failed verify: the named Go tests alone, and none for a non-Go test, a build failure, no log or an unreadable log.
- `TestVerifyGate_RerunsATestFailureOnce` now pins that a failure naming no Go test is not rerun; its rerun rows run the failed Go tests alone.

## Merge danger

**Door:** two-way
**Blast radius:** landing

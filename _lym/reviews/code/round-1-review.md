---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: handler
    location: internal/preflightshed/preflight_integration_test.go:140
    summary: "The \"all preconditions pass\" step now repeats what earlier and later steps of the same flow already assert, so it spends a preflight.Check run on no new behaviour."
    fix: "Delete the step at internal/preflightshed/preflight_integration_test.go:140-142, the `{\"all preconditions pass\", ...}` entry of the steps table. Leave the doc comment line \"Preconditions that all pass yield shedengine.Done.\" in place, since the held-lock step (prime, Done on a clean hub) and the dirty step's closing re-step Call (prime, Done once clean) still assert it. Unverified: that the deletion lowers the package's process and git-call counts. A farm tier2 run of the package on the branch shows that."
---

## Review

The diff changes one test file. It folds the stale-stamp test and both subtests of the reconcile-failure test into `TestPreflight_Scenario`, which now builds one hub with two pairs. It also drops the hub-backed cancelled-context step.
I traced each step against `hubreconcile.ensure`, `walkHub` and `Call`:

- **Held lock.** The stamp is absent, so the reconcile is attempted and times out on the held lock. The check still runs on the prime, and no stamp is written.
- **Unparseable config.** The stamp is still absent, so the walk runs. It fails at pair-b and restores pair-b's snapshot, and the revert then lands on a clean tree.
- **Stale stamp.** `configAwaitsWalk` and the absent stamp both force a walk, which reseeds `lenses.yaml` and writes the stamp.
- **Clean and dirty steps.** These run with a current stamp and skip the reconcile, as the old dirty step already did after its first step.

Each step starts from the state its deleted test relied on.
The dropped cancelled-context step's two assertions are held word for word by `TestCall_CancelledAtEntryReturnsErrorNotStuck`, on the same `entryErr` branch.

The change description's figures match `lym gate report`:
- the tier2 baseline is 225 processes and 225 git calls, and the latest tier2 run on septim measured 170 and 170;
- that run passed 39 tests of 39;
- top-level tests go from 10 to 8, which I counted from the test files.

The description says the fold sheds less because the package built only four hubs.
No other test in the package builds a fixture.

### [LOW] Redundant "all preconditions pass" step

**Location:** internal/preflightshed/preflight_integration_test.go:140

**Issue:** In the old flow this step was the first check on a fresh hub.
In the new flow, three steps already assert Done on a clean hub, and the dirty step ends by asserting Done again on the same prime:
- the held-lock step on the prime;
- the unparseable-config step on pair-a;
- the stale-stamp step on pair-a.

The step pins no behaviour that those steps miss.
Under the test-economy rule a redundant step is a finding, and here it also costs one `preflight.Check` run in a task whose aim is fewer processes.

## Rejected

None of the lens forks raised a finding, so nothing was rejected.
I considered and dropped two points of my own:

- The doc comment's claim that a reconcile failure "warns" is not asserted by any step. Rejected: the deleted test's doc carried the same claim with no assertion, so the diff did not loosen anything.
- The description's "measured on the same farm machine" does not fit the baseline's counts, which the baseline records for no machine. Rejected: the counts do not depend on the machine, so the wording misleads no reader about the figures.

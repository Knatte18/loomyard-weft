```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I checked which test would fail if each critical behaviour the diff adds or changes broke.

**Per critical behaviour, the test that pins it:**
- **Webster's waiting rule, now delegated to `runplan.BatchState.WaitsOnParent`** (`internal/websterengine/waiting.go:15`). This decides whether begin-batch or recover-batch treats a batch as waiting on the parent, so a break could corrupt run state. It is pinned by the existing webster verb tests, which assert waiting status: `internal/websterengine/beginbatch_test.go`, `recordbatch_test.go`, `recoverbatch_test.go` and `internal/webstercli/verbs_test.go`. Covered.
- **`lym report timing` phase split and the `batch_waiting` wait.** The report is read-only: a break mis-states a figure but lands no code, loses no data and corrupts no record or run state. No test is required under the lens, and coverage exists anyway:
  - The new row in `TestComputeTiming` (`internal/reportengine/timing_test.go:658-697`) covers:
    - a landed run's closed wait (1200 s), with span and active seconds;
    - an in-flight weaver run's open wait running to the snapshot (3000 s);
    - an undecodable state copy reported as a finding.
  - The updated `loomRowPhases` rows and the `every` and `newtail` rows pin the phase split.
- **`runplan.ParseState` decoding a committed state copy.** Read-only, not critical. The same `TestComputeTiming` row exercises it through the public surface: the valid copies decode, and the `{bad` copy gives the "does not decode" finding.
- **Parts that only read the records and gate nothing critical:** the `Since` seed-stamp bound, a deletion commit closing a wait, and a tip without the file. No test is required, so these raise no finding.

**Test economy:**
- The diff adds no new test function. The new case is one row in the broad `TestComputeTiming` table, and `batchStateJSON` is a test helper in `_test.go`.
- Its expected values are literals (1200, 3600, 2400, 3000), never computed through the code under test, so the row is not tautological.
- The `loomRowPhases` and `every`/`newtail` changes re-point assertions to the new phase meaning; they loosen no check and drop no assertion. The skipped-Describe row keeps its assertion, with only its name updated.

**Findings:** none.

**Tool calls:**
1. Grepped the webster test files for `waitsOnParent` and `DigestStatusWaiting`. My context had the refactored rule but not the tests that pin it.

I created no throwaway repositories.

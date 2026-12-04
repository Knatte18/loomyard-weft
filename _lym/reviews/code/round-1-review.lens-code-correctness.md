```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes in `internal/landingshed` against concrete inputs.

**Per function or branch: the case I ran, and the result**

- `failedTestsRun`, given a log naming the Go test `example.com/m/a TestA`: returns the `-run` call and true. Correct.
- `failedTestsRun`, given a log naming a non-Go test or a build failure: `RerunTargets` gives false, so it returns false. Correct.
- `failedTestsRun`, when `FailedTestsCall` fails to render (an unquotable package): logs a warning and returns false. Correct.
- `failedTestsProbe`, given a result with an empty `Log`: returns "". Correct.
- `failedTestsProbe`, given a log that is missing or unreadable: logs a warning and returns "". Correct.
- `failedTestsProbe`, given the chain's result after a rerun that failed: that result is the rerun's, so its log reports only the tests that repeated. The probe names those. Correct.
- `rerunTestFailure`, given a non-Go failure: `named` is false, so it logs and returns the first result. That is judged with no rerun, as the record asks. Correct.
- `rerunTestFailure`, given a Go failure whose rerun passes, and the same beside budget findings: returns the pass in the first case and the carried budget result in the second. No pass of the gate's own call is recorded, so removing `dropPass` is sound. Correct.
- `repeatsFailure` with no command wired, or a command that reads empty: `gateCall` gives ok false and a nil error, so nothing runs and the result is false. The whole gate then skips the same way. Correct.
- `repeatsFailure` when reading the command fails: returns the error, and `gateChainCommit` ends with `fail`. The deferred restore still runs. Correct.
- `repeatsFailure` when verify returns an error: the error is wrapped, and `gateChainCommit` ends with `fail`. Correct.
- `repeatsFailure` on a passed, skipped or dirty result, a timeout, a runner crash, a config refusal, a budget-only run, or exit −1: each gives false, so the whole gate runs. Correct.
- `repeatsFailure` on a failed result with exit greater than 0: gives true for any such failure, whatever caused it. **Wrong in one case; see F1.**
- `gateChainCommit` when the probe repeats: `verdict` on a failed result with exit greater than 0 gives a non-empty reason with a nil error. `judgeBatchGate` then gives `batchGateBlames`. Correct apart from F1.
- `gateChainCommit` with an empty probe (the chain's own gate): the old path is unchanged. Correct.
- `bisectBatch`: the probe is computed once from the chain's result, and `failed` is replaced by each failing prefix's probe result. When the leader is the culprit, `failAsCulprit` records the probe's log, as the summary states. Correct apart from F1.
- A probe pass on a prefix tree prunes the record by `BaseCommand`, as the whole gate's pass did before. Nothing new here.
- A probe pass of a package run whole is recorded on the prefix tree and leaves state behind. **See F2.**

**F1 — BLOCKING, design.** Location: `internal/landingshed/verifygate.go:495` (`repeatsFailure`), used at `internal/landingshed/finalize_batch.go:459-471`.
- Summary: a probe that fails for a reason unrelated to the probed tests marks the prefix failing, so the bisection blames an innocent run.
- The case: the culprit run adds a new package holding a test that fails. On an earlier prefix that package does not exist. The probe `lym gate test --tier 0 &lt;newpkg&gt; -- -run '^(TestX)$'` then runs `go test` on the missing package:
  - `tierTestTargets` fails to list it and falls back to "every target runs" (`internal/gatecli/tierrun.go:917-921`).
  - `go test` exits non-zero with a setup failure.
  - `repeatsFailure` counts that as a repeat, because its whole test is `Status == Failed &amp;&amp; ExitCode &gt; 0` and not timed out, unjudged or budget-only.
- The result:
  - `bisection.record(prefix, false)` narrows the failure to a prefix that does not hold the failing test.
  - An earlier, innocent run gets `OutcomeFailed`.
  - The runs before it are the only ones that land.
  - When the leader is that innocent run, `failAsCulprit` sends it to its fixer, with the probe's "cannot find package" log as its landing failure record.
  - A fixer attempt is spent on a failure its own tree does not have.
- This corrupts run state: the wrong outcome, and a wasted fixer attempt.
- Evidence: `verifygate.go:495`, `finalize_batch.go:341-342` and `:359-361`, `gatecli/tierrun.go:917-921`.
- Fix: count a repeat only when the probe's log has a failure report that names at least one of the probed tests (`gateslot.RerunTargets` on `result.Log`, matched against the probe's targets). Any other failure of the probe falls through to the whole gate.

**F2 — LOW, design.** Location: `internal/landingshed/finalize_batch.go:459-460` together with `internal/landingshed/verifygate.go:228-246`.
- Summary: when the chain fails only on a package whose tests left a process running, the probe runs that package whole. That call carries no ` -- `. If the probe passes on prefix 1, verifytree records a pass of `lym gate test --wait --stop-on-fail --tier N &lt;pkg&gt;` on that prefix's tree.
- Prefix 1 is the leader's own landing commit on the base. Its tree can equal the tree the leader later gates alone (after the batch is given up or rebuilt).
- `passedByAnotherCall` counts any recorded command without ` -- `, `--card` or the red-first prefix as another call's whole pass. So the one-package probe can wrongly let the leader's own Finalize narrow its gate to the diff form (`finalize.go:1369`).
- The same-head rerun already had this exposure before this diff. The bisection probe adds a new way to reach it.
- Evidence: `verifygate.go:242-246`, `gateslot/tiers.go:624-629` (a whole-package call has no `--`), `finalize.go:1369`.

Tool calls:
1. grep for `passedByAnotherCall` and `keyRunsWhole` callers, and for `tierCallWords`: my context lacked where the narrowing check is used and the exact words of a whole-package call.
2. grep in gatecli and gateslot for missing-package handling: my context lacked how `lym gate test` treats a target that does not exist.
3. grep for gate test's "does not run there" lines: needed to find the code path that drops targets holding no tier test.
4. Read `internal/gatecli/tierrun.go:335-384` (`narrowedSteps`): to see when no command runs.
5. grep and read of `tierTestTargets`: to see that a failed package listing falls back to running every target.

I created no throwaway repository.

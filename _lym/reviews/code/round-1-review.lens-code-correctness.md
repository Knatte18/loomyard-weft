```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed functions and branches.

**Cases I ran through the code**

1. **`gateChainCommit`, new probe-pass branch** (`internal/landingshed/finalize_batch.go:679-682`). Not correct for a chain gate that failed in two tiers.
   - The chain's whole gate failed `TestA` in tier0 and `TestB` in tier2. `checkResult` runs `rerunTestFailure`, which renders `FailedTestsCall` as `lym gate test --wait --stop-on-fail --tier 0 … && lym gate test … --tier 2 …`.
   - `TestA` fails again, so the `&&` stops the command and tier2 never runs again. The rerun's result (`second`) comes back as the result being judged (`verifygate.go:395`, `:408`), and `leadBatch` passes it to `bisectBatch` as `failed`.
   - `failedTestsProbe(failed)` reads `second.Log`, whose failure report names only `TestA`, so the probe holds `{TestA}`.
   - On a prefix where `TestA` passes, the new branch returns a pass without the whole gate. Whether the prefix breaks `TestB` is never checked, and the prefix lands.
   - Before the diff, the whole gate ran here and caught `TestB`.
2. **Same branch, the chain gate failed in one tier only.** `TestA` fails at the tip and the rerun repeats it. Probe `{TestA}` passes on prefix k, which returns a pass. Correct, as long as prefix k's tree passes every test the tip's tree passes.
3. **Same branch, prefix tree against tip tree.** Not guaranteed.
   - Prefix k leaves out runs k+1 to n. A test the tip passes only because of a later run's work can fail on prefix k, and the branch never runs it.
   - The change description admits this under "Design decisions". Before the diff, the whole gate on prefix k's own tree guarded it.
   - Run: run1 changes a helper and breaks `TestC`, which run2 had already updated in its own branch. The tip passes `TestC`, prefix 1 fails it, and prefix 1 now lands.
4. **Same branch, probe status `skipped`.** It returns a pass. That is correct if verifytree skips only a tree it already recorded as passed by this command. I did not open verifytree to confirm what a skip is keyed on.
5. **Same branch, probe status `dirty`, `""` (no command configured), timed out, unjudged, or `ExitCode` below 1.**
   - `repeatsFailure` returns false and the status is neither passed nor skipped, so the whole gate runs. Correct.
   - The empty status from `gateCall` with no command also falls through to the whole gate, which skips the same way. Correct.
6. **Same branch, returned values.** It returns `probed` and an empty reason. `bisectBatch` treats that as `batchGatePassed` (`finalize_batch.go:173-176`), records the prefix as passing and leaves `failed` alone. The deferred restore still runs because `end` is nil on the return. Correct.
7. **`ProbeFailsAgain` path (unchanged).** Correct.
8. **`TestGateChainCommit_ProbeDecidesWhetherTheWholeGateRuns`, row `ProbePasses`** (`finalize_batch_test.go:249`).
   - The probe passes and the whole gate is set to fail. Calls equal `[probe.call]` and the reason is empty, so it asserts what its name says.
   - No row covers a `skipped` probe. That is a coverage gap, which is the affected-set lens's call.
9. **`failedTestsProbe` doc change** (`verifygate.go:438-439`). It says a pass of the probe passes the prefix. That is wrong in case 1, where the probe holds only part of the chain's failures.

**Findings**

- **BLOCKING, design** — `internal/landingshed/finalize_batch.go:679` (`gateChainCommit`). A passing probe stands for the prefix's whole gate, but the probe can hold only part of the tests the chain's gate failed.
  - When the chain's gate failed in more than one tier and the rerun repeats the lower tier's failure, the rerun's `--stop-on-fail` `&&` chain never reruns the higher tier. Its log, which feeds `failedTestsProbe`, names only the lower tier's tests.
  - A prefix that passes those tests then lands without any check of the higher-tier failures it may cause. So "the chain's whole gate failed on those tests alone" (finalize_batch.go:603, :509; doc.go:111) does not hold.
  - Evidence: `internal/gateslot/tiers.go:656-658` and `:708`; `internal/landingshed/verifygate.go:389-408` (`second` returned); `finalize_batch.go:487` and `:524`.
  - Fix: build the probe from the chain gate's first log, the one with every failure, not from the rerun's log. Otherwise, take the probe's pass only when the probe covers every failure of the chain's first report.
- **MEDIUM, design** — `internal/landingshed/finalize_batch.go:679`. A probe pass takes the tip tree's pass of every other test as the prefix tree's pass.
  - A prefix that fails a test which a later run in the chain mends now lands with no gate over its own tree. Before the diff, the whole gate ran on the prefix after a probe pass.
  - The change description accepts this risk ("Design decisions", second bullet). It leaves the parent branch's history with a commit that fails its gate.
  - Evidence: `finalize_batch.go:525-532`; `_lym/landing/summary.md` "Design decisions".
  - Fix: let the parent rule whether that risk is accepted, or keep the whole gate on any prefix shorter than the chain.
- **LOW, design** — `internal/landingshed/verifygate.go:438-439`. The `failedTestsProbe` doc says a pass passes the prefix, which is not true when the probe holds only some of the chain's failures. It goes with the BLOCKING finding above.

No tool calls made, and no throwaway repository created.

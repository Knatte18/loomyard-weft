```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1/F2 change set agrees with its callers, tests and docs.

Findings whose set I left unchecked: none.

- **LOW**: `_lym/landing/summary.md`, the added sentence "This happens when the chain gate's rerun of its failed tests stops at the first tier that fails again."
  - **Summary:** it names only one of the ways a probe ends up holding part of the chain's failures.
  - **Evidence:** `failedTestsProbe` builds `tests` from the rerun's log, which names only what failed again. A first-run test in the same tier that passed on the rerun, or a leaked-process package that passed, is also missing from it. `coversGate` is then false and the whole gate runs. "This happens, for one, when…", or naming both cases, would be accurate.

I found no other disagreement. The comments on the old rule (`doc.go`, `bisectBatch`, `gateChainCommit`, `failedTestsProbe`, the two test comments) match the new code. The `gateChainCommit` and `failedTestsProbe` callers carry the new signatures. `PATTERN-landing.md` is the only background doc my search found that states the batch bisection rule.

Throwaway repositories created: none.

Tool calls:
- A grep across `.go`, `.md` and `.yaml` for statements of the bisection and probe rule: my context had only the files the fixer read.
- A grep for users of `onRerun`, `onFlakyPass`, `testsProbe` and `coversGate` outside tests: needed to confirm the set of sites after the edits.

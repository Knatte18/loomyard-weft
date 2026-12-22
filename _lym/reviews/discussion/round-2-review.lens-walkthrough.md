```yaml
lens: walkthrough
outcome: reported
```

Task: run each decision's mechanism end to end on one concrete case (walkthrough lens).

**Decisions walked**

- **D1**, delete and extend in one part. Case: L1 adds steps 1 to 3 and removes the rows they replace. Purpose met.
- **D2**, the keep standard. Case: `TeardownNotice`, which D7 sends to "Goes". Not met, see finding 1.
- **D3 step 1**, failing gate.
  - `Spent` 0 >= cap 0, so the run goes to `endSpent`. The failed tier summary keeps it off the no-failed-run halt, and no fixer starts.
  - Purpose met.
- **D3 step 2**, dirtying gate. The gate passes, the clean check "after the verify" ends the call, and nothing lands. Purpose met.
- **D3 step 3**, moved parent with no upstream.
  - Parent-tip reads are fetch, then local under the lock, then fetch again in `syncParent`.
  - Moving the parent on the second fetching read lands between the two merges. `mergeAndGate` then merges the new commit and gates that tree.
  - Purpose met.
- **D3 step 4**, ahead and diverged.
  - The lock-free pass takes the upstream tip, and `syncParent` stops before the parent merge.
  - A diverged parent leaves the upstream commit on the task branch. The record names that and gives two ways to handle it.
  - Purpose met.
- **D3 step 5**, leftovers.
  - The existing test already wires the real `RemoveLeftovers` and `MergeInBasePath`, and its resume case stops by an injected error. The same wiring fits the flow.
  - The directory is committed before the first pair is added, so both pairs hold it.
  - Purpose met.
- **D4**, record removal and claim.
  - Cancelled and running records are written under slugs with no pair, as `TestRemovalSeams` does. That test's hub copy and commits go, which offsets the flow's added calls in the tier2 row, since tier2 runs with `LYM_TEST_TIER: 0-2`.
  - `TestCancelUnderWay` keeps three rows for the reading that `registeredBattenAlive` relies on.
  - Purpose met.
- **D5**, unreachable records origin.
  - Checkout stops at `targetWeftTip`. Reconcile reaches `resolveWeftBranch`, which returns an error and never reports that the branch does not exist. The URL is restored after each step.
  - Purpose met.
- **D6**, untouched apart from the `CodeHasOrigin` assignment. Purpose met.
- **D7**, the unreached-rule lists. Case: the teardown texts. Not met, see finding 1.
- **D8**, folding. Case: a fixture that publishes with `Push`, then a fetch step. Purpose met.
- **D9**, dead push code.
  - `Push` and `PushRebaseFree` both call `pushPlainWithRetry("", "", "", ns)`, so a first push still sets the upstream. `rebaseRetryTriggers` is still used by `mapPlainPushError`.
  - Fixtures that publish behave the same. Purpose met.
- **D10**, `namedConfigKeys(module, keys, beamLanding)`. `unnamedBeamKeys` depends only on constants and `beamLanding`, so the three parameters are enough. Purpose met.
- **D11**, part order. Case: L1, then L2, then L3 on the shared Finalize tests. Purpose met.
- **D12**, figures. Case: C1 on `internal/fabriccore`, which has only tier0 tests. A tier1 run still records a row with 0 git calls (slug `revert-landing-fabric-cut`, started 18:44:48). Purpose met.

**Findings**

1. **LOW, consistency**, `_lym/discussion/decision-record.md:323-325`
   - **Summary:** D7 sends "the other teardown result texts" to "Goes", but `TeardownNotice`, `TeardownWayForwards` and `PendingTeardownOf` had 0% coverage in both measured runs. D2's bullet (lines 106-108) keeps one table for a rule no other test reaches, and D7 names no test that reaches these three.
   - **Evidence:**
     - Both coverage runs list `internal/fabriccore/teardownjob.go:180`, `:189` and `:201` at 0.0%.
     - `internal/fabriccore/teardownjob_test.go:110` and `:113` assert the first two in the same test file as the rest of the teardown job rules.
     - Production uses them at `internal/fabricengine/remoteteardown.go:392` and `internal/fabricengine/pendingteardown.go:32`, `:41` and `:43`.
   - **Not established:** whether a test in another package, or a kept core table, reaches them. A grep of `internal` found direct uses of the first two only in `teardownjob_test.go`, and no test naming `PendingTeardownOf`.
   - **Fix:** in D7, assert the three in the kept `FailedTeardownSteps` table, or say they go despite D2's bullet because they are text only.

No BLOCKING finding.

**Tool calls (6)**

1. `configChangeNotice` in `internal/landingshed/finalize.go`: my context lacked its body, needed for D10.
2. The bodies of `Push`, `PushRebaseFree` and `PushCoalesced`, and the test callers of `Push`: my context had only a preview, needed for D9.
3. `TestRemovalSeams`, the account-row test and the draft-claim test: my context lacked their bodies, needed for D4 and D12.
4. The callers of the run-record removal and the tier variables in `gate.yaml`: needed to see what D4's record step drives and what the tier2 row covers.
5. `lym gate report` rows for `internal/fabriccore`, and the callers of the teardown texts: needed for D12 on a tier0-only package and for finding 1.
6. The wiring lines of `finalize_integration_test.go`, and part of `ratchet.go`: needed for D3 step 5, since my context held only a summary of that test.

I created no throwaway repository.

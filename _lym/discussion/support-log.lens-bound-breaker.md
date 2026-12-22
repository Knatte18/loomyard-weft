```yaml
lens: bound-breaker
outcome: reported
```

Task: attack the record's claims and bounds for concrete breaks.

**Findings**

1. **MEDIUM — D3 step 1, a real gate failure with "fixer turns already spent in its attempt record".**
   - The spent stop holds only if the record's entry number matches the entry `Finalize` is called at.
   - Counterexample: `ReadFixerAttempts(path, entry)` returns a fresh record when `rec.Entry != entry`. The test row "a re-entry from another row starts at zero attempts" pins this.
   - A step that seeds the record without that number runs the fixer. `newFinalizeAt` wires no fixer seats, so it would then need the stand-in the record rules out.
   - Fix: say the record is seeded for the entry the call reads, with spent turns at the configured cap.

2. **MEDIUM — D9, `spawnPairPush` goes "once no kept test replaces it".**
   - That condition never becomes true.
   - `internal/fabriccli/testmain_test.go` replaces the variable for the whole test binary, because a detached push "would fork this test binary".
   - D5's kept push flow runs `lym fabric add` through the CLI, now with `--parent` as well, so the kept flows need the override.
   - Fix: drop the item from D9 and keep the seam. The "down a few" production figure for fabriccli goes with it.

3. **MEDIUM — D11, parts with the same "After" "touch different test files".** This is false for both groups.
   - **gitrepo:** helpers defined in `push_test.go` (`newBareRemote`, `cloneFromBare` and others), or their siblings, are used by `gitreads`, `remote`, `replay` and `merge` tests. G3 rewrites that file while G2 builds on it. `replay_integration_test.go` also holds `TestUpstreamSHA` (a read) beside `TestCherryPick` (a write).
   - **landingshed:** the gate, verify and fixer fakes sit in `finalize_gate_test.go`, `verifygate_test.go` and `fixerrun_test.go`, which L2 trims. L3's batch and pre-verify tests and L4's `prreview_wait_test.go` and `finalize_pr_test.go` use some of them.
   - Two parallel landings can each pass and then fail to compile together.
   - Fix: have G1 and L1 move the shared helpers to helper files, as C1 does. Otherwise run these parts in order.

4. **LOW — D2 bound, "A break of W, G, P or U cannot, as far as today's tests catch it."**
   - This is stronger than the evidence. Open risks says the verdicts come from reading, not coverage, so a misjudged deletion lets such a break land.
   - Example: `TestParentGuard_ReleaseFreesOwnRecordAndLeavesAnotherProcessAlone` guards against freeing another run's lock (G). D3's kept row says only "taken by one run only", so it goes. `Store.Release` does check the owner, so the risk is covered in code there.
   - Fix: say "is meant not to", and name the review of the keep clause as the bound.

5. **LOW — D11, "no part spans two packages beyond a one-line edit from D9".**
   - G1 also edits `cmd/lym/gitrepoboundary_test.go`, and C1 edits `internal/fabricengine/pairbranch.go`. Both are one-line edits, so the claim holds.
   - D12 asks for figures "per package it touches", so it would demand figures for `cmd/lym` and `internal/fabricengine`. Say "per package it cuts".

6. **LOW — D12, git-call figures for T1.**
   - The rule bars a rise only in tier1, while T1 adds steps to tier2 flows.
   - Moving work up a tier could satisfy the rule while total calls rise.
   - The tier2 row covers tiers 0 to 2, so require that it does not rise either.

**Claims attacked**

| Claim | Result |
|---|---|
| D3 step 1: spent turns avoid a fixer session | broken unless the entry matches (1) |
| D3 step 3: a wrapper can move the parent and then call the real seam | held; `beforeSync` does this |
| D3: folding in the leftovers test pays for steps 1 to 4 | held on the measured 654 and 467 |
| D3: only one run holds the parent lock, and a release spares others | held in `parentlock` (`SameProcess` check) |
| D4: `settleClaim` is pure | held |
| D9: `Push` and `PushCoalesced` have no production caller | held on the search shown |
| D9: `rebaseRetryTriggers` still used | held, by `mapPlainPushError` |
| D9: `pushSleep` has one test user | held |
| D9: `CodeHasOrigin` never read, `SeedDropped` read only by a test | held |
| D9: `pairRemover` can go with its fake | held; one production call, on the topology |
| D9: `spawnPairPush` can go | broken (2) |
| D10: outcomes of the moved rule | held against the current loop |
| D11: parallel parts touch different files | broken (3) |
| D11: C2 and C3 are independent once C1 moves the helpers | held for `checkFlow` and `ranActions` |
| D2: no critical break lands unseen | overstated (4) |
| D6: only one line changes in `internal/fabricengine` | held |
| D12: no rise in git calls | held for tier1, open for tier2 (6) |

**Further calls** (5)
- Finalize's fixer-attempt and resume lines, `export_test.go` and the `newTestDeps` builder: only their names were in context.
- Users of the gitrepo and fabriccore test helpers, fabriccli's `TestMain`, and `removal.go`: needed for the file-overlap and seam claims.
- Users of `RefusedPushStands`, mentions of deleted tests, the parent-guard release test and `TestCancelUnderWay`: bodies not in context.
- The attempt-record entry check, its test rows and `parentlock`'s `Release`: needed to test step 1 and the lock claim.
- Test names per gitrepo file and users of the landingshed fakes: needed for the parallel-parts claim.

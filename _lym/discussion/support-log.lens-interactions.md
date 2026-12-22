```yaml
lens: interactions
outcome: reported
```

Task: check how the record's decisions interact. I found no BLOCKING findings.

## Findings

**1. MEDIUM, D9 against D5: removing `spawnPairPush` conflicts with the D5 flows.**
- D9 removes the variable "once no kept test replaces it".
- `TestMain` in `internal/fabriccli/testmain_test.go` replaces it for the whole test binary through `SetPairPushForTest`. Its comment gives the reason: a detached push "would fork this test binary, and the tests read the pushed branches on the remote".
- D5 keeps the add, push and sync flow, and moves the `--parent` step and the adoption from origin into it. All of these add pairs, so the condition is never met.
- The acceptance bullet "The code D9 lists is gone" then either fails or makes a writer remove the seam. In that case each kept `add` forks the test binary, or its push fails.
- Fix: drop `spawnPairPush` from D9 and say it stays.

**2. MEDIUM, D11: parts L2, L3 and L4 may run at the same time but share fixtures and a file.**
- D11 says such parts "touch different test files". The notes only say that L1 leaves the rigs alone.
- `fakeVerifyTree` and `newGateFixture` are in `verifygate_test.go`, which L2 trims. `prreview_wait_test.go` (L4) uses the first.
- `newFinalizeGateFixture` is in `finalize_gate_test.go`, also L2's. `finalize_preverify_test.go` (L3) and `locallanding_rules_test.go` use it.
- `TestFinalize_WaitsForItsBatchOnAFirstPassOnly` is a gather test (L3's subject) in `finalize_gate_test.go` (L2's file).
- An L2 that trims a fixture field can land beside an L3 or L4 that still uses it, and the package stops compiling.
- Fix: have L1 move the shared fixtures to a helper file, as C1 does for `internal/fabriccore`, and give each test file to one part. Otherwise run L2 to L4 in sequence.

**3. LOW, D9 and D3 against D2: the order of queue upkeep loses its only check.**
- D2 bounds the loss: a break of W, G, P or U cannot land unseen "as far as today's tests catch it".
- D9 turns `queueUpkeepOrder` into two calls, and D3 deletes its test. The function's comment gives the order a purpose: the backstop first marks a dead mover's runs as landed, then the prune drops entries with no outcome.
- I found no other test of the order in `internal/landingqueue`, `internal/landingshed` or `internal/loomcli`.
- The harm looks small. `Store.Backstop` writes the landing before it looks for the queue entry, so a reversed order would lose the entry's outcome, not the landing.
- Fix: state in D9 that the order becomes unguarded and why no work is lost, and keep the reason as a comment at the two calls.

**4. LOW, D4: one landed pair cannot show both record outcomes.**
- D4 has the landed-pair flow assert that "a cancelled run record is deleted and a running one kept". A slug has one batten run record, and the flow adds one pair.
- Fix: say the second record is written under another slug through the record-removal seam, as `removalseams_integration_test.go` does with no pair. Or drop the running half, which the "running batten" row in the fake table can hold.

**5. LOW, D8 and D9 against D11: `pushSleep` has no clear part.**
- D11 gives dead push code to G1. `pushSleep` is used by `pushPlainWithRetry`, which is live code, and is set by the exhausted-retry test, which belongs to the push flow (G3).
- If G1 removes the field and leaves that test to G3, the package does not compile.
- Fix: give the field and its test to one part.

**6. LOW, D7 against D11: C2 and C3 may both write the shared walk helper.**
- D7 turns similar walk drivers into "one shared helper of the package". C1 only moves the helpers that are already shared.
- The remaining drivers fall in C2 (push side) and C3 (removal, teardown, cleanup), which may run at the same time.
- Fix: C1 writes the shared walk helper, or C2 and C3 keep their own drivers.

## Pairs checked

- D1 and D10 (one rule moves): held.
- D1 and D9 (no new facts types or loops): held.
- D2 and D3, kept list: held, apart from finding 3.
- D2 and D4, the full `settleClaim` table: held, since D2 allows small pure tables.
- D2 and D7, rules nothing else reaches: held.
- D2 and D12, a test kept by the keep clause against "fewer test lines": held.
- D3 steps 1 to 4 and D12, git calls: held, paid for by folding in the leftovers test (654 calls alone).
- D3 step 4 and the flow's unset upstream: held, if the step sets the upstream again on its own hub.
- D3 and D11, L1 deletes what its steps replace: held.
- D3 and D10, both edit `finalize_test.go`: held, since L5 follows L1.
- D3 and D9, queue upkeep: broken (3).
- D4 and D9, `pairRemover` and its fake: held.
- D4 with itself, record outcomes: broken (4).
- D4 and D12, tier1 to tier2 moves: held, since T1 also states the tier2 row.
- D5 and D6, deletions that rest on the engine flows: held.
- D5 and D9, `spawnPairPush`: broken (1).
- D6 and D9, the edit in `pairbranch.go`: held, since the criterion covers test files only.
- D7 and D11, helpers: broken (6).
- D8 and D9, `TestPush` as base while its `Push` steps go: held, since G1 precedes G3.
- D8 and D9, `pushSleep`: broken (5).
- D8 and the constraint on tests named in docs: held.
- D11 and D12, parallel parts of one package: held, since each states its own before and after.
- D11 with itself, landingshed parts: broken (2).
- D11 and the approval in Goal: held.
- Acceptance criteria against D1 to D12: held, except the D9 bullet (1).
- Constraints against D3, D4, D7 and D8: held.

## Further tool calls

1. Read the `internal/fabriccli` test main, `spawn.go` and `export_test.go`, searched for fixture users and backstop tests, and read part of `finalize_queue_test.go`. My context had only a survey's mention of the override and no list of fixture users.
2. Listed the tests in `finalize_gate_test.go` and `finalize_gather_test.go` and the steps of two teardown integration files, and read `Store.Backstop` and `Store.Prune`. My context held neither function and not which file each test sits in.

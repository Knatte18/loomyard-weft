```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked pairs of decisions that act on the same state, then each acceptance criterion and constraint against the decisions it touches.

**Findings**

1. **MEDIUM — D6 against D7 (reedcli's stale-state and retiring tests).** The record gives the same tests two opposite fates.
   - D6's recovery flow keeps "a stale state file", and its CLI lifecycle flow keeps "retiring".
   - D7 deletes "the smokes of reconcile and stale state, … retiring" as checks that only repeat a reedengine rule.
   - So `TestSmokeStaleStateFile` and the retiring tests (`TestRemoveDetach`, `TestStatus_ReportsRetiringPerStrand`) are both kept as flow subtests and deleted as duplicates. The plan writer cannot tell which decision applies.
   - Evidence: D6 tier2 items 1 and 2, and D7 bullet 2.
   - Fix: say which part stays in the reedcli flow (the CLI wiring) and which is deleted (the re-checked rule).

2. **MEDIUM — D4's PackageServer rule against D5 family 3 (attached client).** D4 lets a flow share the package server when it "asserts nothing about the server's whole session set". It says nothing about the server's whole client set.
   - Attach code reads every client on the server: `clientsAtAnotherSize`, `parseClientList`.
   - `internal/reedengine/doc.go` notes that `display-message -c` expands against the most recently active client.
   - Family 3 attaches pty clients. On a shared server, another parallel flow's client changes what a subtest reads, so the test becomes flaky.
   - Evidence: D4 bullet 3, D5 item 3, doc.go "display-message -c run from outside tmux…".
   - Fix: extend D4's own-key rule to tests that read or assert server-wide clients.

3. **MEDIUM — D5 against the acceptance criteria (`contract_integration_test.go`).** That file holds seven tests, not three.
   - D5 keeps three named contract tests. It folds the others "when they re-check a strand, Selvage or window behaviour".
   - `TestDisplayMessageDoesNotErrorForAnAbsentSession` does neither. It pins a tmux wire behaviour that doc.go relies on for the generation probe.
   - The acceptance criteria say reedengine's tier2 tests are exactly the D5 families plus the three contract tests. That forces this wire pin to be deleted or folded somewhere D5 never names, while D2 changes the generation classification that depends on it.
   - Evidence: `TestDisplayMessageDoesNotErrorForAnAbsentSession` at line 437, D5 paragraph 2, and the second acceptance criterion.
   - Fix: keep it as a fourth contract test, or name family 4 as its home.

4. **LOW — D5 and D6 against the "No new test function" criterion.** Two decisions create test functions the criterion does not allow.
   - D5 folds tier0 `fakeTmux` tests into "one test per verb family".
   - D6 keeps trimmed tier0 scripted flows.
   - The criterion allows only "the flows D5 and D6 name and the D2 and D3 tables". The tier0 per-verb-family tests are none of these.
   - Fix: name the D5 tier0 fold in the criterion.

5. **LOW — D3 against D7 (refusals).** D7 deletes tests that pin only wording, and keeps a refusal asserted "by its error kind or sentinel, or by an envelope field".
   - `tentedRefusal(verb string) error` in `internal/reedcli/tented.go` returns a plain error. There is no sentinel.
   - The D3 table can still assert refused or not refused per verb. The record does not say so, and an implementer may instead add a sentinel, which changes production code with no decision behind it.
   - Fix: state that the table asserts refused or allowed per verb.

**Pairs checked**
- D1 and D2/D3 (where extracted functions live): held.
- D2 and D5 (table row before a real-tmux twin is deleted): held. The constraint takes fabric's order: a test is deleted only once its row exists.
- D3 and D6 tier1 window flow: held.
- D3 and D7 (refusal assertions): broken, low (finding 5).
- D4 and D5 (shared server against families 1, 2 and 4 that kill or list the server): held, because D4's own-key rule covers them.
- D4 and D5 family 3 (clients): broken (finding 2).
- D4 and D5 (contract helpers moved into the rig, contract tests kept): held.
- D5 and the contract tests in the acceptance criteria: broken (finding 3).
- D5 family 1 (sole-strand remove) and D7 (deleting reedcli's Windows remove-last test): held, because reedengine keeps the rule.
- D6 and D7 (stale state, retiring): broken (finding 1).
- D6 tier1 flow and the PATTERN-test-speed constraint (tier1 starts no tmux): held. The current enter-session test is already tier1.
- D6 CLI flow replacing `cli_integration_test.go` and the cwd-mutation constraint: held, provided the flow keeps the `clihelp.ExecuteIn` seam that the allowlist reason names.
- D7's critical-fault list and the acceptance criterion on critical faults: held.
- D8 and D4/D5 (whole-package tier2 runs naming one package, within run limits): held.
- D8 and the PATTERN-test-speed constraint (counts, not seconds; no baseline raise): held.
- The `lifecycle.go` file-length constraint and D2 (extraction only shrinks it): held.
- The test-only-code constraint and D2/D3 (extracted functions are called from production): held.
- The new-test-function acceptance criterion against D5 and D6: broken, low (finding 4).

**Tool calls**
- One grep of `internal/reedcli/tented.go` for `tentedRefusal`'s signature and any sentinels, plus `PackageServer` use in reedengine tests and the `Test` functions in `contract_integration_test.go`. My context had the names from the inventory, not the signatures or the full contract-test list.

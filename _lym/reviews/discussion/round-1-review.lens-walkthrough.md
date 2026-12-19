```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each Decision's mechanism end to end on one concrete case and checked the end state against the Decision's purpose.

**Per decision: the case used, and whether the purpose is met**

- **D1.** Case: `internal/reportengine` folds only and keeps every test at `tier0` over `fake_test.go`. Purpose met.
- **D2, farm fallback outcome.** Case: the row "a refused budget re-run that gets no local slots files no finding", traced through `runFarm`, `checkBudget`, `rerunOnFarm` and `rerunOnLocalSlots`. Purpose not met (F1).
- **D2, peer stay-here reasons.** Case: `NoApprovalNamesTheApprovalsAndTheSetupScript` is deleted. Its rendering is still held by a `PeerNoneApproved` row of `TestFarmBar` (`farmroute_test.go:135`), and "approves no peer of" is still held by `TestFarmPair` (`pair_integration_linux_test.go:316`). Purpose met.
- **D2, scope forms.** Case: the `TestGateTest_ScopeFlows` step "a --gate call skips a //lym:only test". The partition is held by `TestPartitionOnlyTests`, and the printed line stays in the kept flow. Purpose met.
- **D2, red-first and budget.** Cases: `TestGateRedFirst` judging maps to `TestJudgeRedFirst_ReadsTheRunsExitCodeAndFailureReport`. `budget_integration_test.go:216` already says the budget corners are rows of `TestBudgetJudgment`. Purpose met.
- **D2, a non-farm move into `gatecore`.** Case: none. Every non-farm family the record lists resolves to an existing `gatecore` or `gatecli` table, so the mechanism has no instance. Not a defect.
- **D3.** Case: `scopesHub` folds into `rig_test.go`, and the farm helpers move into the Linux farm rig. Purpose met; the purity bound is left to review, as stated.
- **D4.** Case: the `//lym:only` keys when the peer-link and own-user flows merge. Both are `finalize` (`farmpeerlink…:61`, `farmlink…:72`). Purpose met. The shared fallback table between the two farm tests is a gap (F2).
- **D5.** Case: `TestFarmPair` is kept, and its acceptance criterion says it fails when a non-farm user is accepted. Purpose not met as worded (F3).
- **D6.** Case: the redundancy run over `./internal/gatecli`. The tier1 files that reference `lymbin` or `os.Executable` land in the "no coverage" list, and the record already routes those to a hand check against D5. Purpose met, though the report decides little of the tier1 cut.
- **D7.** Case: `lym gate test --tier 1 --no-carry --host local ./internal/gatecli`, then `lym gate report --slug test-cut-gate-report`. The `--slug` output has no `gatecli` `package_costs` row today and gets its `latest` entry from this slug's record after the call. `tier_runs` carries `call_id`, `tier`, `host` and `start`. Purpose met.
- **D8.** Case: a comment naming a removed helper. Purpose met.

**Findings**

**F1 — BLOCKING, design.** Location: `decision-record.md`, D2, the farm fallback outcome bullet, with D4's "keeps one flow over a scripted farm".
- **Summary:** the fallback outcomes are decided by the order of effects in `runFarm`, not by a function over read facts, so no `tier0` table can hold them without restructuring the code. Shrinking `TestFallbacksOverAScriptedFarm` to one flow then leaves rules untested.
- **Evidence, `internal/gatecli/farmroute.go:438-520`:** `runFarm` runs the farm attempt, then `farmRerunCause`, then `writeRecord` and `release()`, then `notePlacement`, then `rerunAfterFarm`.
- **Evidence, `farmroute.go:591-612`:** on the budget path, `checkBudget` calls the `rerunOnFarm` closure. That closure runs a second farm attempt, `release()`, `rerunOnLocalSlots` and then `acquireSlot` (`:621-654`).
- **Why a table can't hold it:** the outcome each row asserts, such as which records are written, which placements, "files no finding" and "fails the run", depends on results that only exist after earlier effects have run. The harness also checks ordering a pure function cannot express:
  - the lease is released before the local attempt (`farmroute_integration_linux_test.go`, `executor.observe`);
  - exactly one slot is held during that attempt (`requireHeldSlot`).
- **What already has tables:** the only pure pieces are `farmRerunCause` (`TestFarmRerunCause`, `farmroute_test.go:228`) and `failOnCarriedToolSkips` (`TestFailOnCarriedToolSkips`, `:287`).
- **Conflict with D2's bound:** making the rest pure means turning `runFarm` into a decide-then-act loop. That conflicts with "an extraction changes no behaviour", and D2 leaves it unbounded.

**F2 — LOW, consistency.** Location: `decision-record.md`, D2's farm fallback bullet and D4's farm bullet.
- **Summary:** `fallbackCases()` feeds two tests, and the record says what becomes of only one of them.
- **Evidence:** the scripted rows run in `TestFallbacksOverAScriptedFarm` (`farmroute_integration_linux_test.go:351`). The `noFarm` and listener rows run in the `//lym:only finalize` `TestFarmLeaseFlowsOnOneLiveFarm` (`farmrun_integration_linux_test.go:804-818`).
- **Effect:** moving "the rows of `TestFallbacksOverAScriptedFarm`" into a `tier0` table splits or empties the table the live lease flow iterates. D4's "with the attempt and modules rows inside them" does not cover the fallback rows.

**F3 — MEDIUM, consistency.** Location: `decision-record.md`, the D5 Kept bullet for `TestFarmPair` and its acceptance criterion.
- **Summary:** the kept `TestFarmPair` only tries a destination of user root, so a change that accepts some other non-farm user still passes it. The criterion says it fails in that case, and that does not hold.
- **Evidence:** `pair_integration_linux_test.go:163-168`. Every other destination in the test uses `lymfarm@` (`:110`, `:175`, `:325`).
- **Effect:** `PATTERN-gate-farm.md:43` says `gatecli` refuses any other user, "which its tests hold". As written, the record keeps a test that does not prove that.
- **Fix:** name a non-root, non-farm destination as an assertion the kept test gains, or reword the criterion to the root case.

**Tool calls**
1. Grepped the callers of `fallbackCases()`: my context did not show whether the fallback table feeds a second test.
2. Grepped the peer stay-cause wording and its tests: I needed the home of `gatecli`'s rendering of the peer stay-here causes before D2 deletes those subtests.
3. Grepped the SSH destinations `TestFarmPair` tries: my context held only the test's opening, which showed the root case alone.

I created no throwaway repository.

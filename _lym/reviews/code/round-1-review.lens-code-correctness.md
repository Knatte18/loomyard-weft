```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes through concrete inputs.

**Branches traced**

- **`shedrecipe.splitImplementerGuards`**
  - With no `gates` key, or with no element named `guards`, it returns cfg unchanged. Correct.
  - A complete element `{name: guards, attempts: 1, fixer: arras.gate_fixer, guards: darn-guards}` is stripped from the list. The drift element is kept, and the request carries `GuardsKey` darn-guards and `Model`. Correct.
  - An element missing `fixer` or missing `guards`, an unknown key, or `attempts: -1` is refused, and the refusal names the row, the element and the way forward. Correct.
  - With `attempts` absent, `configInt(required)` refuses it. Correct.
  - When `arras.gate_fixer` reads `""`, `gateFixerModel` returns off, so the request is nil and no pass runs. The element is still stripped before the implementer is built. Correct.
  - When the element is the only one in the list, the `gates` key is deleted. Correct.
- **`shedrecipe.guardPassWhenDone`**
  - A nil request or a nil `Env.GateFixer` returns the producer unchanged. Correct.
  - When `GuardCommand` answers `""`, `resolveGuardsGate` returns nil, the producer comes back unchanged, and no pass runs. Correct.
  - When `GuardCommand` errors, it logs a warning and the row runs no pass. Correct, and matches Darn-Write.
  - When `env.GateFixer` errors, the error is wrapped with the row name. Correct.
  - On the prime, `gateFixerSeam` sees no pair slug and returns `req.Spec` unchanged. `wrapped[0].Gate` is then the always-pass closure, so the guards never run and `left()` stays false. This is consistent with Darn-Write on the prime; no finding.
- **`gatefixer` guarded loop with `attempts: 1`**, guards failing then passing: the first failure spawns fixer 1, the entry is judged again, the guards run again and pass. `failed` ends false, so no notice is posted. Correct.
  - Guards failing three times: fixers 1 and 2 are spawned, then `spent >= 2` stops the loop and the pass stands. `failed` is true and one notice is posted. Correct.
  - `attempts: 0`: at most one fixer, which matches "attempts plus one". Correct.
- **Guards gate returning an error, a pending or terminal result, or a fixer that fails to start:** the pass stands, but the notice wrongly says the guard tests failed after the cold fixer (Finding 1).
- **`loomshed.guardPassOnDone.Call`**
  - Inner error or a non-Done outcome passes through, and no pass runs. Correct.
  - A pass error returns `""` with the error wrapped, which is the call's error. Correct.
  - With `notify` nil, nothing is posted. Correct.
  - A notify error is logged, and the outcome stays Done. Correct.
- **Crash during the guard fixer, then a re-call:** the inner producer and the format step run again, then the pass. `spawning` finds the live record in the same visit directory, because the history length is unchanged, and waits on it before the guard loop. Correct.
- **`loomcli.guardsFixerValues`:** an `AgentGateCall` error is wrapped with the row name. Correct.
- **`loomcli.gateFixerSeam`:** no guards note is added for the guards entry. Correct, since the guards body is the fixer's whole job.
- **`loomengine.LoadTapestryConfig`:** an empty `gate_fixer` skips the check. A malformed value is refused naming `arras.gate_fixer`, since `FullKeyName("gate_fixer")` routes to the arras module. Correct.
- **`landingshed.HandsBack` and `EscalateHalt`:** Finalize with the matching prefix answers true; any other producer answers false. Equivalent to the old switch with Parent-Align removed. Correct.
- **`landingshed.FixerTable`:** finalize mode passes; an empty mode or `"other"` is refused as unknown. `aligned_tip` is always optional. Correct.
- **`landingshed.parentMergeTip` and `readMergeBefore`:** moved without change. `MergeParent` and Finalize still call them. Correct.
- **`shedadapters`:**
  - `startNextGeneration` without review inputs writes the generation record with the number and the amendment base. Correct.
  - `reenterUnchanged` with an unchanged subject now always re-settles, which is the old behaviour with nil inputs. Correct.
  - An old `generation-record.json` that holds `review_inputs` still decodes, since `readRecord` tolerates unknown keys. Correct.
- **`loomcli.isLandingProducer`:** Finalize answers true and every other row false. Correct.
- **`reportengine` `VerifyRows`:** now holds the literal `"Parent-Align"` only, so old histories keep their classification. Correct.

**Findings**

1. **LOW · design · `internal/shedrecipe/entries_implementer.go` (`guardPassWhenDone`'s recorded closure) together with `internal/loomshed/guardpass.go:339`**
   - **Summary:** the notice to the parent says the guard tests "still fail after the guard pass's cold fixer" even when no fixer ran or the tests never gave a verdict.
   - **How:** the recorded closure stores `failed` as true on `err != nil || !result.Passed`. `rowgate.guarded` lets the pass stand without spawning a fixer in four cases:
     - the guards call returns an error (`rowgate.go:231-234`);
     - it returns a pending or terminal result (`rowgate.go:239-241`);
     - the fixer fails to start (`rowgate.go:260-263`);
     - the budget is already spent.

     In each case `left()` reports true. A runner crash or a gate config refusal therefore reaches the orch as a test failure the fixer could not fix.
   - **Evidence:** `entries_implementer.go` diff lines 172-176 (`failed.Store(err != nil || !result.Passed)`), `rowgate.go:231-263` and `guardpass.go:338-340`.

No throwaway repositories were created.

Tool calls:
1. `internal/gatefixer/rowgate.go`, `WrapRowGate` and the guards loop: my context lacked how `Guards` failures, attempts and the always-pass entry interact.
2. `rowgate.go` lines 95-300 (`fixerEntry`, `spawning`, `guarded`, `spawnFixer`): needed to trace the attempt budget and the failure branches step by step.
3. Grep of the `loomshed` weaver and webster files for re-call behaviour: checking re-call idempotence on the error path; it returned nothing usable.
4. Grep of `NewWeaverProducer` and its `Call` doc: the same check; inconclusive, so no finding was raised on it.

```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete case through the code.

**Cases run**

- `rowWrap.guarded` (internal/gatefixer/rowgate.go):
  - With `rf.Guards` nil it returns the gate unchanged. Correct.
  - When the gate returns an error, or a failing, pending or terminal result, the loop is skipped and that result comes back as it is. Correct.
  - When the gate passes and Guards returns an error, the error is logged and the pass stands. Correct.
  - When the gate passes and Guards passes, it returns the pass. Correct.
  - When Guards returns pending or terminal, the result is logged and the pass stands. Correct.
  - When `openStore` or `budget` errors, the error comes back as a gate error. Correct: the same open already worked inside `spawning` earlier in this call.
  - Budget boundary with attempts 0: spent 0 spawns fixer #1, then spent 1 ≥ 1 lets the pass stand. Correct.
  - When the report write or `Spec` fails, a write error comes back. Correct.
  - When `SpawnOrAttach` refuses, the refusal is logged and the pass stands. Correct.
  - When the guard fixer ends normally and `inner` passes, Guards runs again, bounded by spent growing. Correct.
  - When `inner` fails over the fixer's tree, it comes back with the fixer's reply. Correct as documented.
  - When the guard fixer ends interrupted, the loop has no bound. **Finding 1.**
- `rowWrap.spawnAndJudgeAgain` and `spawnFixer` refactor:
  - When mkdir, write or `Spec` fails, an error comes back. Same as before.
  - When the spawn fails, the failure comes back with the "could not be started" line. Same as before.
  - When the spawn succeeds, `markKnown` runs and then `waitThenRun`. Same as before. Correct.
- `splitGateFixer` (internal/shedrecipe/entries_gatefixer.go):
  - `guards` without `fixer` is refused. `guards: 3` and `guards: ""` are refused.
  - `guards` with an empty fixer setting gives a nil request, so `guards` is silently dropped, as documented.
  - Both keys are stripped from what `resolveGateSpec` reads. Correct.
- `applyGateFixer`:
  - A nil request, or a nil `env.GateFixer`, returns early, so `resolveGuardsGate` never runs. That is why landingdeps and envkit, which have no `GuardCommand`, don't break.
  - When guards resolves to nil, `GuardsKey` is cleared. Correct.
- `resolveGuardsGate`:
  - A missing root or a nil seam gives a construction error.
  - An empty call gives nil.
  - When `GuardCommand` errors while the row is built, the whole Darn-Write row fails to build. **Finding 2.**
- `guardCallSource` (internal/loomcli/roundgate.go):
  - When the config is absent it returns "". When the key is undeclared it returns "".
  - When the key is declared it returns `GateCall`. When `GateCall` refuses, it returns the refusal. Correct.
- `gateFixerSeam`:
  - With an empty pair slug it returns the spec unchanged, so guards are dropped and nothing reaches the writer. Correct.
  - With Guards non-nil it renders the note through `AgentGateCall`, and returns that call's refusal as a row error. Correct.
  - The note's wording makes the fixer skip the row's own gate call. **Finding 3.**
- `NewVerifyGate`, round form, used for the guard pass:
  - With mergeBase nil and comment extensions nil, no lints run.
  - When a guard fixer leaves the tree dirty, the guard pass fails with the dirty paths. But `inner` (the darn verify) is re-judged first and fails dirty, back to the writer. That matches the existing behaviour.

**Findings**

1. **MEDIUM, design. internal/gatefixer/rowgate.go:449-484 (`guarded` loop).** With repeatedly interrupted guard fixers, the loop spawns fixers without bound inside one gate arrival.
   - `rowStore.budget` does not count interrupted records (internal/gatefixer/rowstore.go:125-127).
   - When a guard fixer ends interrupted and its replacement cannot start, `waitReplacingInterrupted` returns the interrupted outcome. The same happens once replacements pass `interrupted > attempts+1`. `waitThenRun` then marks the record terminal as interrupted.
   - After that, `inner` passes and Guards fails again. `spent` has not changed, so `spawnFixer(store, spent+1, …)` spawns another fixer on the same `report-n`/`reply-n`, and so on with no limit.
   - `spawning` spawns at most one fixer per arrival, so it has no such loop. The documented "a visit spawns at most attempts plus one fixers" does not hold here.
   - Fix: bound the loop per call, for example on interrupted records as well, or with one guard fixer per arrival.
2. **LOW, design. internal/shedrecipe/entries_gatefixer.go:178-182, internal/loomcli/roundgate.go:674-680.** A config refusal for the guards key at row construction stops the whole Darn-Write row, even though the guard pass is meant to be optional.
   - `resolveGuardsGate` returns `GuardCommand`'s error, and `applyGateFixer` then fails `darnWriteEntry`.
   - `guardCallSource` turns a declared but unrunnable `darn-guards` key into such an error, for example one listing an undeclared tier. That makes the writer row unbuildable.
   - The same refusal at run time only logs and lets the pass stand (rowgate.go:452-454). The two paths disagree.
3. **MEDIUM, design. internal/loomcli/gatefixer.go:625-626 (`guardsNoteFormat`).** The note tells the guard fixer to run the guards call "wherever this prompt says to run the gate call".
   - So the fixer never runs the body's `{{.fix_gate}}` (darn-write) call (contracts/stencils/gatefix/gatefix-body-darn.md).
   - A regression the guard fix makes in the diff's own packages is first seen when `inner` is re-judged. rowgate.go:483 then returns that failure to the writer.
   - The goal says a guard failure goes to a fixer, never to the writer. Telling the fixer to run both calls would catch this before the writer sees it.

No throwaway repositories created.

Tool calls:
- Read `rowStore.budget`, `Live` and `reportPath` in internal/gatefixer/rowstore.go: my context lacked how the budget counts interrupted records, which finding 1 depends on.

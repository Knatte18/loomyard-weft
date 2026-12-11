```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that read or write the state each decision changes.

**F1 — BLOCKING — D2 (with D9): moving `accept-held` off `held` turns off the Bouncer's own escalation at `full`, which the record never mentions**
- Evidence: `internal/loomcli/wiring.go` (~937) builds `shedrecipe.Env.FullAutonomy` as `Decide(ActionAcceptHeld, level, read) == VerdictHeld`. `internal/shedrecipe/entries_bouncer.go` passes it to `shedadapters.BouncerConfig.FullAutonomy`.
- In `internal/shedadapters/bouncer.go`, `blockingEscalates()` (~1627) and `awaitsOperator()` (~1779) read it.
- With `full` at `orch`, `FullAutonomy()` answers false at `full`. A Bouncer with `AutoAccept` would then accept a round past its spent budget over an open BLOCKING entry. That is lym accepting, with no escalation, unless `BlockingEscalates` is set.
- This contradicts D2's purpose, which is that the orch settles the accept and reports it.
- The fix: decouple "escalate over BLOCKING" from the held verdict, for example with its own row or with the `accept-held` verdict being not `lym`. Then state what the Bouncer does at each level.

**F2 — BLOCKING — D2: moving the unread column to `off` makes the Bouncer bound fail open**
- Evidence: the comment at `wiring.go` ~935 says the bound "fails closed" because the unread column held. After the move, an unread level answers `operator`, so `FullAutonomy()` is false and the spent-budget auto-accept passes BLOCKING.
- `sheddriver.acceptHeld()` (`stopidentity.go` ~265, used at `drive.go` ~822 for `AwaitsOperator`) also stops reading the operator-only check when the level is unread.
- The record states the unread move but not this effect. Any fix for F1 must also keep the unread case closed.

**F3 — MEDIUM — D2: the remaining `held` readers are left half-alive, and the record names only circling**
- Evidence: two more sites compare with `VerdictHeld`:
  - `sheddriver/stopidentity.go:267` gates `AwaitsOperator` facts.
  - `arbiterstop/heldround.go:23` (`RoundHeld`, called by `beamcli/dobbyautonomy.go` ~138, the held-round-hold path) holds a run.
- At the shipped table neither ever fires at `full` again. Under a `held` override (D8) both fire again.
- D2 says only "`circling.go`'s refusal at a `held` verdict stays". It should say that all four `held` readers (circling, wiring's FullAutonomy, the sheddriver awaits check and the arbiterstop hold) keep their meaning under the override.

**F4 — MEDIUM — D8: the bound "only a tracked file, which the operator commits and review sees" does not hold**
- Evidence: the per-task lookup reads the task worktree's own beam.yaml first, per PATTERN-config-layers and `tasksetting.go`. So a run's own agents, whose writes are their own, can write `autonomy_cells` in the task worktree's tracked `_lym/config/beam.yaml` and widen their own run's cells, such as `accept-held`.
- Finalize never carries config files (`landingshed/finalize.go` ~905–930 only issues a notice), so neither the operator nor a landing review sees it.
- The fix: read overrides only from the beam and prime places, or state this bound honestly.

**F5 — LOW — D8: the key must stay out of `beamsetting.TaskKeys()`**
- Evidence: `dobbyengine/tasksetting.go:87` takes its key list from `beamsetting.TaskKeys()`. `boardengine/task.go:475` derives the accepted `run_settings` keys from the same list.
- Adding the key there, which is the natural way to get the chain lookup, would let `run_settings` accept it, against D8.
- The record should say the key gets its own lookup over the chain and is not a TaskKey.

**Paths traced**
- **D2 / `accept-held`:**
  - `loomcli/circling.go` refusal: survives, now override-only.
  - `loomcli/wiring.go` `FullAutonomy` into the Bouncer: breaks (F1, F2).
  - `sheddriver` `acceptHeld` into `AwaitsOperator`: survives at read levels, opens when unread (F2, F3).
  - `arbiterstop.RoundHeld` via `dobbyautonomy`: survives (stops holding at `full`, as intended).
  - `autonomyengine/item.go` `VerdictHeld` case: survives, since `rowOf` never maps `accept-held`.
- **D5:**
  - The prompt hook already tells injected creel mail apart (`TypesInject` match in `hook.go` ~150). The mark fits there: survives.
  - `replyHook` marker gate: changed by D5 and consistent.
- **D8:**
  - Finalize config handling: survives, no carry.
  - Task-worktree file read first: breaks the stated bound (F4).
  - `TaskKeys` shared with `run_settings` acceptance: risk (F5).
  - Local layer: closed by Guard, survives. The Seed-Child local rewrite only equals `run_settings`, which never carry the key.

**Tool calls**
1. Grepped production readers of `ActionAcceptHeld` and `VerdictHeld`; my context had only circling.
2. Read `stopidentity.go`, `heldround.go` and `wiring.go` around the held checks, to see what each gates.
3. Grepped users of `FullAutonomy`, `acceptHeld` and `RoundHeld`, to find what the wiring feeds.
4. Read the Bouncer's `FullAutonomy` uses, `drive.go`'s `AwaitsOperator` gate and `dobbyautonomy`'s `RoundHeld` call, to judge what survives.
5. Read Finalize's handling of beam keys and the `TaskKeys` users, to check the landing and `run_settings` paths for D8.

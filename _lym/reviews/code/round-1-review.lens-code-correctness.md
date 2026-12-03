```yaml
lens: code-correctness
outcome: reported
```

Restating my task: code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

## Per function or branch: the case I ran, and whether it is correct

**`farmBar`, `internal/gatecli/farmroute.go:129-162`**

- **Equivalence with the old `farmRoute`.** I checked each conjunct of the old expression against the case that now returns a reason. The old expression barred a run when any of these held:
  - `!Enabled`
  - `Listen == ""`
  - `placeOn == local`
  - an overlay flag
  - a `checkoutRoot`
  - `pool == nil`
  - `inherited`
  - `copies != 0`
  - the counter clause
  - `SharedBuild`
  - `MemoryMB != 0`
  - `NoFarm && host != farm`

  The new switch has one case per conjunct, and every case returns a non-empty string.
  The old counter clause was `goJSON || (vstest && results == "" && inv <= 1)`. It is false in exactly the three cases the new switch splits it into: another counter, vstest with results, and vstest with more than one invocation.
  The `!NoFarm || host == farm` clause becomes `NoFarm && host != farm`, which is equivalent.
  Correct: no run is newly sent to the farm and none is newly kept local.
- **Zero `cfg`** (`Enabled` false and `Listen` "" together): the first case wins and returns `gate.farm.enabled is false`, which names the first missing key. Correct.
- **`Enabled` true, `Listen` "":** returns `gate.farm.listen is empty`. Correct.
- **`placeOn` local:** returns `the call's host is local`. `asksForFarm` is false for this call unless `--host farm` is given, but that cannot happen: `--host farm` sets `placeOn` to farm through `gateHost` at `farmroute.go:180`, so the line never prints. Correct.
- **`args` holding `--overlay` spelled apart from its file:** returns the overlay reason. Correct.
- **Nil `e.pool`, everything else allowed:** returns `the call runs outside a hub`. Correct for a call with no hub bound, the `else` branch at `run.go:190`.
- **`e.inherited`, and `copies` = 2:** each returns its own reason. Correct.
- **Counter `"exit-code"`:** returns the counter reason. The output is correct, but the branch is unreachable in production:
  - `gateslot` refuses at load any counter other than go-json and vstest (`internal/gateslot/tiers.go:303-309`).
  - The synthetic vet tier is built with `counterGoJSON` (`internal/gatecli/tiers.go:353`).

  The old conjunct already held this check, so the bar is unchanged. The new reason text and test row cover a state the code's own guarantees rule out.
- **vstest with `Results` TRX:** returns `gate.tiers.tierN.results asks for a results file…`. Correct, and the key matches the `results` yaml tag.
- **vstest with 2 invocations:** returns `the run has 2 invocations…`. Correct.
- **go-json with 2 invocations:** returns "", as before. Correct.
- **vstest with `SharedBuild`, `--host farm`:** returns `gate.tiers.tier0.shared_build is true…`. Correct, and the key matches the yaml tag `shared_build`.
- **`MemoryMB` 512:** returns the `memory_mb` reason. Correct.
- **`NoFarm` true, `placeOn` farm from the setting, `request.host` "":** returns `gate.tiers.tier0.farm is false, which only the call's own --host farm overrides`. Correct.
- **Same, with `request.host` farm:** returns "". Correct.
- **Guard or vet run, `run.number` 2:** the reason cites `gate.tiers.tier2.<leaf>`, while the label printed is `guard tier2` or `vet tier2`.
  - The vet tier is synthetic and carries none of `SharedBuild`, `MemoryMB`, `Results` or `NoFarm`, so only call-level reasons apply to it.
  - The guard run takes its tier's settings, so a cited key is that tier's own.

  Correct.

**`asksForFarm`, `farmroute.go:166-168`**

- **`--host farm` with `gate.farm.enabled` false:** `placeOn` is "" because the `run.go:198` guard skips `gateHost`, but `request.host` is farm, so it returns true and the line prints. Correct.
- **`beam.gate_host: farm` with no `--host`, and `gate.farm.enabled` false or `gate.farm.listen` empty:** `run.go:198` never calls `gateHost`, so `placeOn` stays "" and `request.host` is "". It returns false and the run stays local without a word.
  Wrong against the doc line the diff adds (`doc.go:509-510`), and against the commit message: both say a call whose `beam.gate_host` names the farm prints the line, with a false `gate.farm.enabled` as the example rule.
- **`beam.gate_host: farm` in a plain worktree, farm keys set:** `placeOn` stays "" because `run.go:198` requires `plainRoot == ""`, so this also returns false and prints nothing. This is the same gap.
- **`beam.gate_host: farm`, farm on, hub worktree:** `placeOn` is farm and it returns true. Correct.
- **auto or local:** returns false. Correct.

**`runGreenAware`, `run.go:610-616`**

- **Barred run under `--host farm`:** prints `gate test: tier0 runs on this machine, not the farm: <bar>` once, then `onFarm` is false and the run goes through `runWithSlots`. Correct: the line prints once per run, and the later `cause` line at `run.go:635` cannot also print, because that block runs only when `onFarm`.
- **Allowed run** (`bar` ""): no new line, and the placement path is the same as before. Correct.
- **`stderr` nil:** `printLine` returns without writing. Correct.
- **Bar and print happen before the slot wait:** no state changes, so no failure path is left half-done. Correct.
- **A run green in full:** it returns `reportCarried` before the bar check, so it prints no line. Correct, since it runs nowhere.

**`keynames.go` constants:** each leaf matches its `gateslot.Tier` yaml tag (`counter`, `results`, `shared_build`, `farm`), and `memory_mb` comes through `gaterun.TierMemoryMBLeaf`. Correct.

## Findings

1. **MEDIUM, design.** `internal/gatecli/farmroute.go:166` (`asksForFarm`), with the claim at `internal/gatecli/doc.go:509-510`.
   - **Summary:** a call whose `beam.gate_host` is `farm` still runs silently on this machine when `gate.farm.enabled` is false, when `gate.farm.listen` is empty, or when it runs in a plain worktree. The reason is that `placeOn` is resolved only inside `run.go:198`'s farm-on, hub-worktree guard.
   - **Contradiction:** the added doc line and the commit message both promise the line for `beam.gate_host` naming the farm, and use a false `gate.farm.enabled` as their example. Only `--host farm` reaches that reason.
   - **Evidence:** `internal/gatecli/run.go:198-199`, `internal/gatecli/run.go:495` (the comment says `placeOn` is "empty, read as auto, while the farm is off"), `internal/gatecli/farmroute.go:167`, `internal/gatecli/doc.go:509-510`.
   - **Fix:** resolve `beam.gate_host` for the notice even when the farm keys are unset, or narrow the doc line and the claim to the call's `--host`.
2. **LOW, design.** `internal/gatecli/farmroute.go:148-149`, the other-counter case, with its test row at `farmroute_test.go:134-135`.
   - **Summary:** this branch can never fire in production. Tier load refuses any counter other than go-json or vstest, and the vet tier is built with go-json. The diff gives it a reason text and a test row asserting a state the code's own guarantees rule out.
   - **Evidence:** `internal/gateslot/tiers.go:303-309`, `internal/gatecli/tiers.go:353`.
   - **Fix:** the case could be dropped together with its row. Equivalence holds either way.

Out of lens, as a note only: a `--host farm` call in a plain worktree, with the farm keys set and a pool present, would reach `placeTier` with an empty `placeOn`. That behaviour is pre-existing and the diff does not change it.

I created no throwaway repositories.

Tool calls:
- `placeTier`, the vet tier build and the `plainRoot` lines in `farmchoice.go`, `tiers.go` and `run.go`: to trace how an empty `placeOn` and a vet run flow, which the manifest did not cover.
- The pool and green setup at `run.go:112-130`, and `RunRecord.HostOr`: to see how a plain worktree's call is set up and to confirm the run-record claim.

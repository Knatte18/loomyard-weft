```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I walked through every function and branch the diff adds or changes, each with a concrete input.

**List: function or branch, case run, result**

- `upkeepOnFarm`:
  - gate `upkeep`, host `""` → true. Correct.
  - gate `upkeep`, host `farm` → false. Correct, because that case is already decided by `--host farm`.
  - gate `""` → false. Correct.
  - gate `card`, host `""` → false. Correct.
- `gateHost`:
  - `upkeep` with no `--host`, `location` nil → `farm`. Correct: `lookupGateHost` is never reached, so no error is swallowed.
  - `upkeep` with `--host local` → `local`. Correct.
  - `upkeep` with `--host auto` → `auto`. Correct.
  - A non-upkeep call with no `--host` → falls through to `lookupGateHost`, and its error path is unchanged. Correct.
- `gateHost` call site (`run.go:207-215`):
  - Farm disabled: `placeOn` stays `""`, and `farmBar` returns its first case, `gate.farm.enabled is false`. Correct.
  - Upkeep call with no `--host` and the listener fails to start: prints "tiers run on this machine". `placeTier` later reads no farm and runs locally. Correct.
- `farmBar`, `NoFarm` case:
  - `NoFarm`, gate `upkeep`, host `""`, `placeOn` `farm`: passes every earlier bar and returns `""`. Correct.
  - `NoFarm`, gate `upkeep`, `--host auto` → bar message naming both overrides. Correct.
  - `NoFarm`, `--host farm` → `""`. Unchanged and correct.
  - Upkeep in a plain worktree or outside a hub: an earlier bar (`plain`, `pool == nil`) fires first. Correct.
- `asksForFarm` (body unchanged): an upkeep call with no `--host` gets `placeOn == farm`, so a barred run prints its stay line. That matches the new doc comment. Correct.
- `weighMachines` / `moveLine` (unchanged, newly reached by upkeep calls): with `placeOn` `farm`, the choice is pinned to the farm while it is up. If the farm goes down, `farmUp=false` and the run moves to this machine. Correct.
- `farmRerunCause(result, toolSkipsStand)`:
  - Pass, `toolSkips` 1, `toolSkipsStand=true` → `""`. Correct.
  - Same with `false` → "skipped … on the farm". Correct.
  - `noVerdict` with `toolSkipsStand=true` → no-verdict cause, since that check comes first. Correct.
  - Shortage, crash or slice pressure with `toolSkipsStand=true`: those checks run before the skip check, so they still cause a rerun. Correct.
  - Empty `toolSkips` with `toolSkipsStand=true` → `""`. Correct.
- `runFarm`, where an upkeep farm pass with skips stands:
  - The cause is `""`, so `checkBudget` runs with `rerunOnFarm` (the re-run stays on the farm), the lease is released, then `report` runs.
  - `report` writes a record with `Host` set to the farm machine, exit code 0. `toolSkipLine` names the skips with "so its pass is not carried; way forward: re-run the same command with --host local".
  - `runEnd.toolSkipped=true` stops the green carry at `run.go:662`.
  - No state is left inconsistent. Correct.
- Detached front re-issue (`detachfront.go:390-392`): an upkeep call with no `--host` adds no `--host` word, so the detached child takes the same upkeep-with-no-host path. Correct.

**Findings**

None in this lens. I found no wrong result, no swallowed or misreported error, and no inconsistent state on a failure path in the changed code.

Out of lens, for the handler: `toolSkipsStand` keeps an upkeep farm pass for a skip on any missing program that `missingToolSkip` matches (`counters.go:94`), not only "dotnet is not on PATH". The parent's added decision accepts only dotnet skips. This is a scope question.

**Tool calls**
- `internal/gatecli/detachfront.go` lines 370–400: whether the detached re-issue keeps an upkeep call's empty `--host`. My context had only the `add(hostFlag, r.host)` grep hit.

No throwaway repositories created.

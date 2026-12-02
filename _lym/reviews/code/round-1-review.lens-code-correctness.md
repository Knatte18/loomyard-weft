```yaml
lens: code-correctness
outcome: reported
```

My lens is code-correctness: I traced each branch the diff adds or changes, using concrete inputs.

**What I traced**
- **`decodeTier` (`internal/gateslot/tiers.go:248`):** correct for all three inputs. No `farm` key gives a nil pointer, so `NoFarm` is false. `farm: true` keeps it false, and `farm: false` sets it true. The new line adds no error path, and the strict loader accepts the key through the `tierFile` tag `yaml:"farm"` at `tiers.go:98`.
- **`farmRoute` (`internal/gatecli/farmroute.go:113-117`):** I ran these cases, with every other condition true unless noted. All are correct.
  - Tier without `NoFarm`, any host: same result as before the change. The new clause adds `true`, so nothing regresses.
  - `NoFarm` tier, no `--host`, `beam.gate_host: auto`: returns false. Read `e.request.host` is empty, so the tier stays local as the Goal asks.
  - `NoFarm` tier, no `--host`, `beam.gate_host: farm` (so `placeOn` is `farm`): returns false. The clause reads the call's own `request.host`, not the resolved `placeOn`, so the setting cannot send the tier. This matches the Goal's "whatever `beam.gate_host` says".
  - `NoFarm` tier, `--host farm`: `gateHost` returns `request.host`, so `placeOn` is `farm`. The function returns true, as the Goal's "`--host farm` still sends it" asks.
  - `NoFarm` tier, `--host local`: the earlier `placeOn != local` check returns false first. Correct.
  - `NoFarm` tier, `--host auto` with the setting at `farm`: returns false. Correct, since the call named auto, not the farm.
  - `--host FARM` (upper case): `run.go:486` refuses it with an exact-match check against `beamsetting.GateHostValues()` before routing, so no wrongly cased value reaches `farmRoute`.
  - `NoFarm` tier, `--host farm`, but the run is inherited, uses `--copies`, has an overlay, runs on a temp checkout, or the farm is off: returns false. The new clause is ANDed after those guards, so `--host farm` never overrides them. Correct.
  - Detached front run of a `NoFarm` tier with `--host farm`: `detachfront.go:392` forwards `--host`, so the relaunched call keeps the override. Correct.
- **The caller at `run.go:778` with `farmRoute` false:** the run skips `placeTier` and `runFarm` and goes the normal local way. It never waits on the farm, even with `placeOn == farm`. `farmchoice.go:199`'s `Pinned` is reached only through `placeTier`, so a `NoFarm` tier is never pinned to the farm. No inconsistent state on that path. Correct.
- **Other ways onto the farm:** the only callers of `placeTier` and `runFarm` are in the `onFarm` branch at `run.go:781-787`, and `RequestFarmLease` is reached only through `listenerLeaser`. Nothing bypasses `farmRoute`. Correct.

**Findings:** none. No wrong result, swallowed error or inconsistent failure state in the changed code.

**Tool calls:** one `grep` in `internal` for callers of `placeTier(`, `RequestFarmLease(` and `runFarm(`. I needed it to confirm nothing sends a tier to the farm without going through `farmRoute`, which the manifest did not cover. I created no throwaway repository.

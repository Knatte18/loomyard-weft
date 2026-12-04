```yaml
lens: code-correctness
outcome: reported
```

Task: correctness review (code-correctness lens) of every function and branch the diff adds or changes.

**Cases traced**
- `farmlisten.State.AwaitsFirstDial` (state.go:114–116):
  - zero `Started` from a record an older binary wrote → false. Correct.
  - Fresh listener, no farms, `Lost` nil, started 5s ago → true. Correct.
  - Started exactly `FirstDialGrace` ago → false. Correct.
  - Record with `Lost` set after a farm was held → false, so the redial branch owns the case. Correct.
- `farmlisten.Run` record (run.go:81): `Started` is set before the bind. On a bind failure the record carries `BindCause`, and `Farm` returns the bind cause before any dial check. Correct.
- `State.Started` `omitzero` JSON: the module is on Go 1.26, so `omitzero` is honoured. An older binary ignores the key, and a newer one reads an old record as zero. Correct.
- `listenerLeaser.Farm` (farmroute.go:62–94):
  - Not live, draining or socket cause → returns before `awaitedDial`. Correct.
  - Redialing → `errFarmExpected` for every call, as before. Correct.
  - No farms with `asksForFarm` false → "no farm is connected". Correct: an `auto` call runs here at once.
  - No farms with `asksForFarm` true and `awaitedDial` returning "" → "no farm". Correct.
- `awaitedDial` (farmroute.go:102–110):
  - Stamp missing or unreadable → `lastFarmStart` returns zero, and `now.Sub(zero)` is far past `farmStartRetry`, so "". Correct, though a stat error other than not-exist is ignored, as before.
  - Stamp 1s old → expected. Correct.
  - Stamp exactly `farmStartRetry` old → not expected. Correct.
  - Stamp or `Started` in the future (wall clock stepped back) → `now.Sub` is negative, so a dial reads as expected. See finding 2.
- `farmStartStamp` / `lastFarmStart` (farmssh.go:408–422): the same path and the same zero-on-error behaviour as the inline code they replace. Correct.
- `startFarmInBackground` refactor: same decision, and it still touches the stamp before the start. Correct.
- `awaitExpectedFarm` (farmchoice.go:155–178):
  - Leaser error not wrapping `errFarmExpected` → returns at once with `waited` false. Correct.
  - Expected dial that ends → the loop exits on the first reading without `errFarmExpected`. Correct.
  - Failed SSH start to a farm that is off → loops until the stamp ages past 60s or the monotonic 60s deadline, then returns "no farm", and `placeTier` places the tier locally. Bounded.
  - Cancelled context → returns `ctx.Err()`. Correct.
  - Printed bound: see finding 1.
- `placeTier` re-request path (farmchoice.go:133–139): a farm request that failed because the listener was replaced mid-wait meets a fresh listener with `Lost` nil. For a call that asks for the farm, `AwaitsFirstDial` waits, and a new connection makes `since` later than `started`, so the request is made again. For an `auto` call, "no farm" is returned and it runs locally. Correct and bounded: each re-entry needs a new failed grant.
- `placeTier` ticker branch: `errFarmExpected` while the run waits on the farm keeps `farmUp`, and the new cases are reached only when no farm is held. Correct.
- Later tiers of one call: after the first tier's wait, the stamp and the listener are both older than their spans, so the later tiers do not wait again. Bounded per call to about 60s, unless the clock is skewed (finding 2).
- `leaser()` (farmchoice.go:404): `asksForFarm` is read from `e.placeOn` and `e.request.host`. `placeOn` is set in run.go before any tier runs. Correct.
- `DefaultBackoff` → `farmwire.RedialBackoffCeiling` (30s): the value is unchanged. Correct.
- `farmExpectBound` = max(30s, 45s, 60s) = 60s. Correct.
- New test rows: the `Started` round-trip through JSON keeps nanoseconds. The stamp mtime set by `Chtimes` at `now - farmStartRetry` reads as at least 60s old at `Farm`'s later `now`, and a coarse filesystem rounds it down, so it reads older still. The row outcomes are deterministic.

**Findings**

1. **LOW, design** — farmchoice.go:167. The wait line prints `farmExpectBound` (1m0s) for every expected-dial case. A lost farm's redial ends after `RedialGrace` (30s) and a fresh listener's after `FirstDialGrace` (45s), so the line overstates the wait the case it names allows. Before the diff, a redial line printed 30s. Evidence: farmchoice.go:167, and the `Redialing` bound at state.go:104.

2. **LOW, design** — farmroute.go:103–107 and state.go:115. A `Started` stamp or a start-stamp mtime in the future, after the wall clock steps back, gives a negative `now.Sub(...)`, which counts as a dial expected. The monotonic deadline bounds each wait to 60s, but each `--host farm` call's first tier then waits the full 60s until the wall clock catches up. This widens the existing `Redialing` exposure (`Lost.At`, 30s) to two more sources and a 60s bound. Evidence: farmroute.go:106 `now.Sub(started) < farmStartRetry`, state.go:115 `now.Sub(s.Started) < FirstDialGrace`.

No throwaway repositories created.

Tool calls:
1. Read farmchoice.go:86–190, the `placeTier` and `awaitExpectedFarm` loop bodies; my context held only the diff hunks of them.

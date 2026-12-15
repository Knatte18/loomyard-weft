```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on concrete inputs.

**Per function and branch: the case run, and the result**

- `orchWeekRate`, nil samples: `reset` is 0, `period` is empty and the loop does not run. `active` is 0, which is below `minimumActive`, so it returns (0, false). Correct.
  `minimumActive` is always positive: `resolvePacing` refuses `parsed &lt;= 0` (`pacing.go:100-102`). So with `active &gt;= minimumActive` there are at least two period samples, and `period[0]` and the division by `now - period[0].At` cannot hit an empty slice or a zero span.
- `orchWeekRate`, samples with no seven-day window (a plan that lacks it): every sample is dropped and it returns unrated. Correct.
- `orchWeekRate`, a sample missing the window between two that hold it: the filter drops it, and its neighbours pair across the gap. Correct, and the same rule as `measureRates`.
- `orchWeekRate`, the "earlier week" test row: the -20h sample has another reset, so the filter drops it.
  - With the current code, the rate is 1/10h = 0.1, the limit is 98 and 99 is held.
  - Without the filter, the rate would be 1/20h, the limit 99, and 99 not held. So the row pins the filter. Correct.
- `orchWeekRate`, a falling percentage inside one reset: `max(..., 0)` clamps it. Correct.
- `orchWeekRate`, a window that never rose, orch alone, pairs spanning 10h: the rise is set to 1, the rate is 0.1, and the limit is 98 at 20h to the reset.
  One point is an upper bound on use a tick never showed, so the bound is conservative. Correct.
- `orchWeekRate`, a pair whose earlier sample has an active orch but whose later one has none: the pair is skipped, but its wall time stays in the denominator. This matches the doc ("hours no orch ran count as zero") and `measureRates`' later-sample convention.
- `orchWeekRate`, a pair with two orchs and one build launch, rise 3: the orchs' share is 2 and their active time is twice the span. Correct as documented.
- `orchWeekRate`, the minimum-time test row: the orchs are active 10m, under the 15m minimum, so it returns unrated, the limit is 85 and 86 is held.
  Without the minimum check, the rate would be 0.1, the limit 98, and 86 not held. So the row pins the guard. Correct.
- `orchReserveLimit`, unrated: returns `orchReserve`. Correct.
- `orchReserveLimit`, rated with a need larger than the key's room (rate 0.1, 160h to the reset): `max(85, 84)` gives 85. Correct.
- `orchReserveLimit`, a seven-day window the plan lacks: `window(sevenDayWindow)` is always present, since `forecastAccount` appends every name in `accountWindows`. `resetsIn` is 168h and `used` is 0, so the account is never held. No panic. Correct.
- `orchReserveLimit`, a reset that passed since the reading: the window counts as fresh with `used` 0, so the account is never held. Correct.
- `orchReserveLimit`, `orch_reserve` set to 100: the limit is 100, so the account is never held, as before. Correct.
- `orderCandidates` setting `orchLimit`: it is the only production place that builds a `pickCandidate`. Every caller of `holdOrchReserve` (`accountrow.go:281`, `accountreserve.go:95`, `accountswitch.go:93`, `accountadmit.go:61`, `accountverbs.go:246`) passes an order from it. So no caller can reach `holdOrchReserve` with an `orchLimit` of 0. Correct.
- `holdOrchReserve`'s held predicate, `weekUsed &gt; orchLimit`, used the same way in `otherAdmits` and in the refusal loop: consistent. Correct.
- The refusal text: it names the candidate's limit. With `percentText` rounding, a week at 98.0 % against a limit of 97.96 % reads "98% used, past the 98%". Cosmetic.
- The `ShowAccounts` line when a rate is measured: `scoreText` rounds to two decimals, so a measured 0.004 points an hour prints as "measured 0 points an hour" next to a limit near 99. Cosmetic.
- Only sessions whose kind is exactly `orch` count, through `launch.Kind == agentname.RoleOrch`. `sessionKind` records the launch's role, and the codebase treats numbered orchs (`orch-N`) as orchs through `agentname.MatchesRole` (`adoptcli/caller.go:62`, `scope.go:155`).
  The main orch's launch role is exactly `orch` (`orchcli/start.go:38,234`). I did not confirm that any `orch-N` strand launches through claudeengine with that role.

**Findings**

1. **LOW, design.** Location: `internal/shuttleengine/claudeengine/forecast.go:426`. The orch match is exact equality, not `agentname.MatchesRole(launch.Kind, agentname.RoleOrch)`.
   A numbered orch's burn, kind `orch-N`, would count as nobody's. That understates the need and loosens the reserve.
   Evidence: `forecast.go:426`; `statusline.go:125-138` (the kind is the role); `adoptcli/caller.go:62` ("a numbered orch included"); `agentname.go:333-344`.
2. **LOW, design.** Location: `forecast.go:444`, `return rise / now.Sub(period[0].At).Hours()`. The denominator starts at the period's first sample, up to a day back, not when the orchs started.
   An orch launched 30 minutes ago on an account that task sessions used for the last 23 hours is measured over about 24 hours. Once it reaches the minimum active time, its forward need is diluted about 48 times and the account is released close to its limit.
   This follows the documented wall-time choice, but nothing bounds it when the orch has just started. Evidence: `forecast.go:438-444`, `sessionledger.go:201` (samples are kept 24h).
3. **NIT, design.** Location: `accountverbs.go:236`. `scoreText` rounds the shown orch rate to two decimals, so a small measured rate shows as "0 points an hour" while the limit it gives is under 100. Evidence: `pickorder.go:270-271`.
4. **NIT, design.** Location: `pickorder.go:224-225`. When the week's use and the limit both round to the same tenth, the refusal can read "X% used, past the X%". Evidence: `forecast.go` `percentText`, one decimal.

No error path is swallowed: the new functions return no errors and make no fallible calls.

**Tool calls**
1. Grepped `agentname` and the orch call sites, to learn whether orch launches record a numbered role. The context held only `MatchesRole`'s definition.
2. Read `orchcli/start.go` around `orchStrandName`, to see the main orch's launch role. The context lacked it.

I created no throwaway repository.

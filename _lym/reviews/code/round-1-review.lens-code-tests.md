```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or changes, I looked for the test that would fail if it broke.

**Critical behaviours and the tests that pin them**

- **Shipped horizon default is 1h (template and `resolvePacing`).** `TestLoadConfig` pins `Horizon: "1h"` from the template (`internal/shuttleengine/claudeengine/config_test.go:82`). `TestAccountForecast_Refusal` gets its settings through `templatePacing`, which calls `New().pacing()` (`forecast_test.go:41-48`), so the shipped value drives every row.
- **Early in a five-hour window, admission counts only one hour of burn.** Pinned by rows `AFirstRunWithFourHoursLeftForecastsOnlyTheNextHourAndAdmitsAtFiftyEight` (58) and `ASixthRunRefusesForecastingNinetyEight` (98, refused), `forecast_test.go:412-419`. With a 4h horizon these rows would give 82 and 242, so going back to the old spread fails them.
- **The horizon is capped at the reset near the window's end.** Pinned by row `HalfAnHourBeforeTheResetASixthRunForecastsOnlyToTheResetAndAdmitsAtSeventyFour`, `forecast_test.go:421-424`. If `min(resetsIn, horizon)` were dropped, this row would forecast 98 and refuse.
- **Open reservations count in the burn, and lapsed ones do not, under the new horizon.** Pinned by `AnOpenReservationCountsInTheBurn` (98, refused) and `ALapsedReservationCountsNothing` (90), `forecast_test.go:426-434`. Each row still checks what its name says.
- **The seven-day forecast is capped at the horizon.** Pinned by `ASevenDayWindowForecastsOnlyToTheHorizonAndAdmitsAFirstRunAtFiftyTwo` (52), `forecast_test.go:436-438`. Without the cap it would forecast 290.
- **A seven-day forecast over the target refuses nothing.** Still pinned by `ASevenDayForecastOverEveryTargetRefusesNothing`. The usage moved from 90 to 94, so the forecast of 98 stays above the 95 target (`forecast_test.go:444-446`). This is not a loosened check: the row still asserts an exact forecast and no refusal.
- **`window_room` dividing by the 1h horizon in the pick order.** This is a scoring change, not a break that lands wrong code, loses data or corrupts a record or run state, so the lens's missing-test rule does not apply. No finding.

**Findings**

None.
- No row the diff adds or changes duplicates another, and none could fold into a broader test: the single new row is a case in the existing table-driven test, which is that broad test.
- Every expected value is a hand-computed literal, so no test is tautological. I checked each one against `forecast()` (`forecast.go:144`): 50+8=58, 50+6·8=98, 50+6·8·0.5=74, 50+5·8=90, 50+2=52, 50+2·2=54, 94+2·2=98.
- The changed test doc comment adds no assertion on static prose.

**Tool calls**

1. Grepped for `templatePacing` in `forecast_test.go`, to confirm the refusal test resolves the shipped template rather than a hand-built setting. My context held only its call sites.

I created no throwaway repositories.

Task: check the fixer's edit to `_lym/landing/summary.md:50` (adding the `internal/hubreconcile` after-change figure) for agreement with its surroundings.

Findings:

1. **LOW**: `_lym/landing/summary.md:49-51`. The new line says `internal/hubreconcile` took "20.6 s on the base and 63.2 s on this change, at a load average of 39–49."
   - **Load range.** The 39–49 range comes from the 5-minute and 1-minute figures that `uptime` printed after the run (39.43 and 48.90). It is not a reading taken during the run. The gate also reported `wait 68.5s`, `wall 65.9s` and a per-package time of 63.2 s, so the range is approximate.
   - **Base load.** The 20.6 s base figure has no recorded load, which the line does not say. The line therefore reads as two loads where only one is known.
   - **Wording.** The added sentence "do not compare" covers this. The line would be more exact if it said the base run's load was not recorded.

2. **LOW**: `_lym/landing/summary.md:49`. "No package-level gain is claimed until both sides are measured at the same load" still stands beside the new `hubreconcile` pair.
   - **Agreement.** It agrees with the new "do not compare" sentence, so nothing contradicts it.
   - **Scope.** The sentence now sits above a line about a different package, which can be read as covering `hubreconcile` as well. That is harmless, since the code there is unchanged.

No other disagreement found. The figures in the first and second tables are untouched. The "`hubreconcile` is unchanged" design decision at line 19 still holds. `lym loom validate-description` returned ok.

Throwaway repositories created: none.

Tool calls made: none; my context already held everything this lens needed.

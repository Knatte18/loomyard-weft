```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to a goal point of the decision record and each goal point to a change.

**Decisions** (the record holds no `Added after Discussion` entries):
- **G1, the board entry's Idea:** the "blocked until" time comes from the current refusal, as the reset of the window that refuses, and not from a value stored by an earlier block (`_lym/discussion/decision-record.md:12`).

**Per change:**
- **C1, `forecast.go:225-256`:** `refusalUntil` returns the reason together with the refusal's end, and `refusal` wraps it. This traces to G1. It gives a live block's stored end, the five-hour reset, the seven-day reset, or the zero time when the fallback cap refuses or nothing refuses.
- **C2, `accountverbs.go:150-151` and `accountverbs.go:206-215`:** `ShowAccounts` prints the `until` time from `refusalUntil` instead of the stored `BlockedUntil`, and its doc comment changes to match. This traces to G1.
- **C3, `doc.go:165`:** the package doc line on the blocked-until time is forced by C2, because the documented behaviour changed.
- **C4, `accountverbs_test.go:437-481`:** the two `refusingTests` rows are forced by C1 and C2, as the regression test of the fixed behaviour.

**Per decision:**
- **G1:** built by C1 and C2, with C3 and C4 forced by them.

**Findings:** none. Every change traces to G1 or is forced by a change that does, and G1 is built. The diff touches no file outside `internal/shuttleengine/claudeengine`. The stored `BlockedUntil` that the other consumers read (`pickorder.go:158`, `accountadmit.go:62,99`, `accountrenew.go:137`) is unchanged, and each of those reads checks `blocked(now)` or headroom first, so no unrequested change spreads to them.

**Outside my lens, one line:** G1's "the reset of the window that refuses" may not hold when the five-hour window has no live reading. In that case `refusalUntil` returns `now.Add(5h)` (`forecast.go:178,245`), and that time is no window's reset. The correctness lens or the handler owns that question.

**Tool calls:** none. I made no tool calls and created no throwaway repository.

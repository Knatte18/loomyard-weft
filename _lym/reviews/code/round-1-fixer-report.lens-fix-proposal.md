```yaml
lens: fix-proposal
outcome: reported
```

**Task:** fix-proposal lens, challenging the reviewer's proposals the fixer carried out.

**1. MEDIUM. F1's set of callers is incomplete, and `_lym/landing/summary.md` now overstates it.**
- Changed text: the F1 fix, and the summary line "The seat-table and Webster rows halt on it as a transient agent API error".
- `internal/landingshed/fixerrun.go` sends any non-timeout chair outcome to `default: outcome.end = fixerEndNoReport`.
- `internal/landingshed/fixreview.go` only special-cases `OutcomeTimeout`. An api-error chair falls to `ParseFixReviewReport` and becomes `fixReviewEndNoVerdict` with a parse error.
- Both run seat tables (`f.seats.Run`, `deps.FixerSeats.Run`), so with no `APIErrorRetries` an uncleared stall now reaches them as api-error.
- Neither wraps `ErrAgentDiedOnAPIError`, so neither is transient and the summary's claim is false for these rows.
- `landingshed/aheadalign.go:311` and `driftengine/verify.go:989` also run tables. I did not check how they map this end.

**2. LOW. F1 marks a failed login as a stall worth re-running.**
- Changed text: `endOnAPIError`, `if !run.apiErrors.rejected { result.DeathCause = SessionCauseAPIError }`.
- An `authFailed` turn end whose login is not renewed is "handled as any other API error" (`retryAPIError` comment). It now ends with `DeathCause` api-error.
- The step loop then re-steps it, and burler retries it, against the same dead login.
- The proposal excluded only the rejected model, on the ground that no retry mends it. The same ground applies to a failed login.

**3. LOW. F4 and F10 together under-subtract excluded time after a reattach.**
- Changed text: `awakeSince` and `APIErrorResend.Excluded`.
- The stored value includes machine sleeps that only the old waiter observed (`run.sleeps` is in memory). A new waiter's `deadlineExcluded` lacks them.
- Example: a 2h sleep, then the re-send (stored 2h), a new waiter, then a 1h pause. `max(0, 1h − 2h) = 0`, so the pause counts and the run ends on the first uncovered tick.

**4. LOW. F5 turns a one-time transcript read into a read on every tick.**
- Changed text: the `case run.usageLimited(...)` arm of `boundAPIErrorStall`.
- A usage-limited session past the bound returns from that arm on every tick until the deadline. Each tick opens and reads the transcript.
- When only a fork hit the limit, each tick also runs `forkStoppedOnUsageLimit`.
- The old code read it once, when the hook line was parsed.

I found no breaking case for the F2, F3, F6 or F7 proposals.

Tool calls:
1. Grep for `OutcomeDied`/`OutcomeTimeout` consumers and the `TurnEndUsageLimited` body: my context held neither.
2. Read `landingshed/fixerrun.go` and `fixreview.go` outcome mapping, and grepped table-run sites: these callers were not in my context.

No throwaway repositories created.

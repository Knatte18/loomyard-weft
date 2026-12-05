```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer applied as proposed (F1, F2, F3, F4, F7). I made no further tool calls.

**1. LOW — F4, `docs/reference/claude-accounts.md` Admission section, the added sentence "as [the paragraph on expected session time](#admission) describes".**
- The link points at the section that contains the sentence itself.
- The expected-time paragraph sits inside `### Admission`, before `### Order`, so the anchor goes nowhere useful.
- Dropping the link, or saying "the paragraph below", would read the same.

**2. LOW — F3, `internal/shedrun/usagehistory.go#AppendSessionSpan`, the `os.Remove(path)` between the two `appendSpan()` calls.**
- The first `state.UpdateJSON` has already released its write lock when it returns the `ErrDecode` error, because the lock is deferred inside `UpdateJSON`.
- A concurrent session end can repair or rewrite the file in that gap. The remove then deletes a valid history.
- The loss is bounded, since the file is a cache and the next append rebuilds it, but the proposal's "remove then retry" is not atomic under the lock.
- The test covers only the single-process case.

**3. LOW — F1, `forecast.go#fitRefusal`, the skip `rate*min(expected, statusLineWindowLengths[window.window]).Hours() > bound`.**
- The skip uses the window's full length, not `window.resetsIn`.
- Take a five-hour window at 50% used with 3h to its reset, a session rated 24 points an hour, and an expected time of 5h.
  - The fit forecast is 50+72=122%, a real overrun, but own = 24×5 = 120 > 95, so the check is skipped.
- The horizon forecast still judges that window (50+24×1=74%, admitted at the default one-hour horizon), so the launch is admitted and meets the limit.
- This follows the proposal's stated intent, since such a session could never fit a fresh window, so the hole is deliberate.
- A configured `claude.pacing.horizon` shorter than the remaining time widens it.
- The doc comments state the exception without this caveat.

**4. No finding — F2, the `expected == 0` shortcut in `launchroom.go`.**
- With a known time the pending reservation is excluded by `withoutPending` in the closure, and a refusal returns the original ledger with the reservation kept.
- `launchroom_test.go` pins that: one reservation and one wait after the refusal.
- The kept reservation still counts in other worktrees' burn until it lapses after ten minutes. That is the existing behaviour for any untaken reservation.

**5. No finding — F7.**
- The deleted one-hour row had the same usage, rate and active count as the four-hour row, and both fit. It pinned nothing the four-hour row does not.

Tool calls: none.

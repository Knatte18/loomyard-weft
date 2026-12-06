```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 fix, the new line in `docs/reference/claude-accounts.md` about the fallback cap lifting.

No findings.

The new line says the cap lifts once the five-hour reading has reset since it was taken. It matches `fiveHourResetSinceRead` at `forecast.go:224-227`, which is true only when a five-hour reading exists and its `ResetsAt` is not after `now`. It also matches the condition at `forecast.go:312`.

I built three cases that could make the line wrong, and none does:
- **No five-hour reading.** An account with only a seven-day reading keeps the cap. The line speaks only of a five-hour reading that has reset, so it stays true. This is the open F2 call; the line neither settles it nor contradicts it.
- **Seven-day window at its limit.** `refusalUntil` refuses at `forecast.go:308` before it reaches the cap. The line states only the cap's own condition, so this does not make it false.
- **Account with a rate.** The cap does not apply at all. The line sits in the sentence group about an account with no rate, so a reader takes it as scoped there.

The next line, "A window whose reading has reset reads fresh…", does not clash with the new one.

Calls made:
1. `grep` of `fiveHourResetSinceRead` in `forecast.go` to read its condition, because the context held only the call site at line 312.

No throwaway repositories created.

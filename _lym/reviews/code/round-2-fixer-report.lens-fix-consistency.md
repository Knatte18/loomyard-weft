```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that the F1 change set agrees with its surroundings.

1. **MEDIUM**: `internal/shuttleengine/claudeengine/accountreserve.go:20-21`, the `ReserveAccount` doc comment (a twin left unchanged). It states an admission rule the code no longer holds.
   - It reads: "It is admitted when its five-hour window forecasts no more than the five-hour target with the session, and no usage limit blocks it."
   - `refusal` now also refuses a seven-day window at 100 % with pacing on, and `pickorder.go:152` uses it for the candidates `ReserveAccount` orders.
   - The matching sentences in `forecast.go`, `doc.go`, `docs/reference/claude-accounts.md`, `docs/overview.md`, `template.yaml` and the summary were updated; this one was not.

2. **LOW**: `_lym/landing/summary.md`, the Tests bullet "The pick, reservation and account-view tests that relied on a 95 % or 90 % five-hour use, or a full seven-day window, to refuse now use a use past the new target in the five-hour window".
   - Beside the new sentence "with pacing on a seven-day window already at its limit does" refuse, a reader would take it that a full seven-day window no longer refuses, which is why those tests moved.
   - A full seven-day window refuses again after this fix, now with the text `seven_day is at its limit, 100% used`. The bullet describes the test moves without saying so.

I found no other disagreement in the sibling text I checked.

Tool calls:
- grep over `internal`, `docs` and `_lym/landing` for admission and seven-day wording: my context only had searches with narrower patterns.
- `git diff main...HEAD` on the test files, plus a grep for `refusal` and five-hour consumers: my context lacked the branch's test moves and the consumer sites.
- Read of `accountreserve.go:14-31`: that file was not in my context.
- grep of the `accountadmit.go` comments and of admission wording in `shuttleengine` and `dobbyengine`: those comments were not in my context.

I created no throwaway repositories and edited nothing.

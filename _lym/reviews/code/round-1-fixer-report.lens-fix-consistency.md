```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1/F2 change set (`96f3d727e`, `e9450875f`, and the `_lym/landing/summary.md` edit).

1. **LOW**: `docs/reference/claude-accounts.md`, the F2 line "and none when nothing refuses or no reset ends it, each window's use, reset and forecast, and its active sessions per kind."
   The added line breaks the 120-character line rule.
   Evidence: its text measures 123 characters, and `prose`'s Line-breaks rule says a line of 120 or more breaks it.
   The branch's previous commit, `8b792be42`, was a fix for exactly this.

2. **LOW**: `internal/shuttleengine/claudeengine/forecast.go`, the new `refusalUntil` doc line "It is also the zero time when the refusing five-hour window has no live reading, since no known reset ends that refusal."
   It breaks the same rule.
   Evidence: the text after `//` measures exactly 120 characters, and the rule says "A line of 120 characters breaks the rule; 119 passes".

3. **LOW**: `_lym/landing/summary.md`, the new case bullet "a five-hour forecast over the target on a window with no live reading, ... since no known reset ends that refusal."
   The bullet above it still reads as the complete account of the `none` cases, and the unchanged bullet "a five-hour forecast over the target gives the five-hour window's reset" is now unqualified and contradicted by the new one for a window with no live reading.
   Evidence: both bullets are in the same list under "The time now comes from the refusal the line prints". Qualifying the earlier bullet with "on a window with a live reading" would make them agree. The new bullet is also over 120 characters.

I found no other disagreement. The `ShowAccounts` doc comment ("`none` when nothing refuses or no reset ends it"), the sentence at `doc.go:165` and the F2 doc wording all hold for the new zero-time case. The grep showed no existing test row in `accountverbs_test.go` expecting a time for a window with no live reading.

Tool calls:
- One Bash call: it measured the lengths of the lines added in `HEAD~2..HEAD` and grepped `cli.go`, `doc.go`, `accountverbs_test.go` and `docs/reference/*.md` for blocked-until mentions. My context had neither the line lengths nor those sibling mentions.

No throwaway repositories created.

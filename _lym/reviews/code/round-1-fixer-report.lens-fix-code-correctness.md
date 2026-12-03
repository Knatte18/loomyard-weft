```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by the F1 and F2 fixes.

**Findings**

1. **LOW** — added lines in `docs/reference/claude-accounts.md` (the F2 sentence) and `internal/shuttleengine/claudeengine/forecast.go` (the new `refusalUntil` doc line) break the line limit.
   The prose rule says each line stays under 120 characters of text, and 120 itself fails.
   The doc line beginning "and none when nothing refuses or no reset ends it, …" is 123 characters.
   The comment line "It is also the zero time when the refusing five-hour window has no live reading, since no known reset ends that refusal." is 120.
   Each can be split at its comma before "each window's use" or "since".

No correctness findings in the code. I traced `refusalUntil`'s five-hour branch with these inputs:

- **Never read, with an empty `Windows` map:** the nil-map read gives `ResetsAt` 0, which is not after `now`, so the time is zero.
- **Reset passed, or equal to `now`:** the time is zero, matching the live-reading test in `forecastAccount`.
- **Live reading:** the result is `now.Add(resetsIn)`, as before the fix.
- **Plan lacks the window:** the branch is skipped.

`refusal` discards the time. `ShowAccounts`, the other user of `refusalUntil` in the grep, prints `none` for a zero time and still prints the reason. The fix added no test.

**Tool calls**

- `git diff HEAD~2 HEAD -U0` piped through `grep` and `awk`: measured the added lines' lengths, which my context did not show.

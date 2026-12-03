```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the F1 and F2 fixes.

**Findings left unchecked:** none. I reran both F1's and F2's searches.

**MEDIUM: `lym claude account show` help text still describes the old behaviour (F2's set, missed member)**
- **Changed text:** `docs/reference/claude-accounts.md:283-284` now says the command prints "the time its current refusal ends: a usage limit's block's end, or the reset of the window that refuses, and none when nothing refuses or no reset ends it".
- **Defect:** the verb's `Long` help at `internal/claudecli/cli.go:231-232` still says it prints "whether it admits one more session or why not, and the time a usage limit blocks it until."
- **Evidence:** this is the premise F2 raised against the reference doc, at a second site the review did not name. The printed value comes from `forecast.refusalUntil` (`internal/shuttleengine/claudeengine/accountverbs.go:206-216`), so a five-hour or seven-day reset is printed where the help promises only a usage-limit time.

**F1 set:** no findings. `refusalUntil` has two callers: `refusal`, which discards the time, and `ShowAccounts`. The other "blocked until" sites (`internal/battencli/overviewaccounts.go`, `internal/boardengine/beammodes.go`, `docs/reference/claude-accounts.md:273`, `internal/shuttleengine/claudeengine/accountrenew.go:137`) read the stored `BlockedUntil`, not this derived time, so their wording still holds.

Tool calls:
1. Grep for `refusalUntil`, `resetsIn` and "blocked until" variants across `internal`, `docs` and `cmd`: my context's earlier grep excluded tests and missed some phrasings.
2. Grep for descriptions of `account show` and "a usage limit blocks" across `internal`, `docs`, `cmd` and `README.md`: my context had only a truncated, narrower listing.
3. Read the `accountShowCmd` help text in `internal/claudecli/cli.go`: my context showed only isolated lines of it.

No throwaway repositories were created.

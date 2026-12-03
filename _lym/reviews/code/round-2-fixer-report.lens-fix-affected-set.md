```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that the F1 fix covers every sentence and test that depended on "the seven-day window refuses no session".

Findings left unchecked: none. F1 is the only finding.

1. **MEDIUM**: the `ReserveAccount` doc comment, `internal/shuttleengine/claudeengine/accountreserve.go:20-21`, was not changed although the fix changed the behaviour it states.
   - **Summary:** it still gives the admission condition as the five-hour forecast and no usage-limit block, so with pacing on, an account whose seven-day window is at 100 % reads as admitted when it is now refused.
   - **Evidence:** "It is admitted when its five-hour window forecasts no more than the five-hour target with the session, / and no usage limit blocks it." The fixed `refusal` in `forecast.go` also returns `seven_day is at its limit, …% used` when `week.used >= 100`. This is a twin of the sentences updated in `doc.go`, `claude-accounts.md`, `overview.md`, `template.yaml` and the `forecast.go` header. The comment already left out the fallback cap before this fix.

The searches showed no other stale statement of the rule. In the test search, the only row putting a seven-day window at 100 % is the new `ASevenDayWindowAtItsLimitRefuses`.

Tool calls (3):
- `git grep` for seven-day and admission wording across non-test files: the parent's search used narrower phrases.
- `git grep` for tests with a full seven-day window, plus admission prose in the account, CLI and dobby files: my context lacked those files and a search for 100 % rows.
- `git grep` for the `ReserveAccount` doc comment and other five-hour mentions: the first hit showed only one line of the comment.

I created no throwaway repositories.

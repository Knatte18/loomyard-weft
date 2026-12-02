```yaml
lens: fix-consistency
outcome: reported
```

Findings of the fix-consistency lens:

1. **LOW** — `docs/reference/claude-accounts.md:96`, in the Rows section: "A row an older build wrote, which names `default`, a number as its value or no letter, reads as no row".
   - After F1, `accountRow.usable()` accepts a legacy number as `Value` when it reads as the row's own letter, and `resolveSetting` writes such rows (`Value: "2", Letter: "B", Account: "2"`).
   - The doc line now contradicts the code and the tests `ALegacyNumberSettingReadsAsItsLetter` and `ALegacyNumberIsWrittenAsItsNumberWithItsLetter`.
   - A row whose value is a number but whose letter is missing or different is still unusable.
   - Evidence: the rewritten `usable` in `accountrow.go` accepts `AccountFormLegacyNumber` when `letter == r.Letter`.
   - Fix: drop "a number as its value" from that line, or say a number counts only when it reads as the row's letter.

2. **LOW** — `internal/shuttleengine/claudeengine/accountrow.go`, the `rowKeep` and `decideRow` docs.
   - They still say a task row is "checked at launch against its own value, so a fixed letter follows the machine's map".
   - This is accurate enough. I changed nothing and flag nothing further.

3. **LOW** — the board listing: a worktree set to a legacy number `2` never matches the pick letter `B`.
   - `resolveListedAccount` compares `held.Pick.Letter != value`, so it always appends `, runs on 2`.
   - The review already accepts this, so I report it as noted, not as a defect.

Everything else I checked agrees with the change:
- The F6 reverts match across `boardcli/doc.go`, `listedaccount.go`, `claude-accounts.md` and the test map.
- The `LookupAccount`, `checkTaskSetting` and dobbyengine `doc.go` wording agrees.
- `accountLaunch(number)` has no caller left on the old signature.

Tool calls (1 of 6): one grep over docs and Go files for stale "a number as its value", "answered as" and "reads as no row" wording. My context lacked `claude-accounts.md`'s Rows section and the `claudeengine/doc.go` text.

Throwaway repositories created: none.

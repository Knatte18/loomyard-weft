```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix change set against its siblings.

1. **MEDIUM**: `_lym/landing/summary.md`, "## What changes", the sentence "The next-`auto`-pick row is unchanged: it already chose only among the hub's accounts."
   - The F4 fix makes this false. `nextAutoPick` (`accountpick.go`, new `case len(order) == 0`) now gives a new reason, "no registered account is one the hub's letters map to". That reason reaches both `AccountOverview`'s next-pick row and the last line of `lym claude account show`.
   - `AccountOverview` also gains a warning for a list that maps to no registered account, with its own way forward. The summary mentions neither.
   - Its "## Tests" section also omits the new `TestClaude_AccountOverview` row `AListMappingToNoRegisteredAccountIsAWarning`.
   - The fixer edited this file only on the blast-radius line (F5). After any further edit, `lym loom validate-description` needs to run again.

I found no other stale twins in what I searched. The warning wording in `claudeengine/doc.go`, `docs/overview.md`, `docs/reference/claude-accounts.md` and the `AccountOverview` doc comment agrees with the code, given that with an empty list the hub's accounts are every registered one.

Tool calls (1 of 6):
- One grep over the sibling package docs, help text and the two docs files for account and warning wording, because my context held only parts of them. I created no throwaway repositories.

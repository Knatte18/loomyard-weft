```yaml
lens: fix-affected-set
outcome: reported
```

Task: check, as the fix-affected-set lens, that the plan edits cover every member of each set the gate findings are about.

Findings left unchecked: none.

No findings.

- **Card 1 file list:** every declaration that card 1 moves or edits sits, at `HEAD`, in a test file the new `**Custom:**` list names. The other files that match only call these helpers.
- **Card 8's old `Uses` set:** all six bullets are gone, and `**After:** 1-gatecli-rig` replaces them. No other card's `Uses` or `After` names a member that card 1 used to target, so no other dependency edge was lost.
- **The three gate check sets** (`glyph-ambiguous`, `redundant-file-target`, `create-already-exists`): the `lym loom validate-plan` run in context came back `ok`.

Tool calls (no throwaway repository created):
- `git grep` at `HEAD` for the declarations of the moved names under `internal/gatecli`: my context showed only the plan's attribution of names to files and a grep of some of them.
- `awk` over the `Uses` and `After` blocks of all cards: my context held only the blocks of cards 1 and 8.

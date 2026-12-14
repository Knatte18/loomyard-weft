```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the edits to cards 4, 7 and 8 against their siblings, the overview and the decision record.

no findings

Tool calls:
- `grep -n -E "reset|IsCommit"` on `_lym/discussion/decision-record.md`: my context held only a few of its lines, and I needed D4's and D6's reset wording and the added card 4 entry to compare against the changed text. No throwaway repository was created.

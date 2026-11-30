```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, confirming the fix covers every member of each set-premised finding.

Findings left unchecked:
- F2: its premise is one divergence, not a set, and this change set holds no edit for it.
- F3: its premise is a single site (the `waitErr` branch), so there is no set search to rerun.

Checked:
- **F1:** `internal/loomcli/checklist_test.go` has no "verify or agent" left and 42 lines with the new wording. A search of the tree and `_lym/landing` found no other site still making the old agent or "every wait" claim.
- **F4:** `docs/overview.md` says only "state and wait lines", so it is not stale. I found no other doc describing the wait-line forms.

no findings

Tool calls:
1. Bash grep for the old F1 wording and a test-file count: my context had not shown a tree-wide search after the edit.
2. Bash grep for wait-line descriptions in `.go`, `.md` and `.yaml` files: my context lacked any docs that restate the forms.
3. Read `docs/overview.md` lines 2055-2076: call 2 showed only one line of that passage.

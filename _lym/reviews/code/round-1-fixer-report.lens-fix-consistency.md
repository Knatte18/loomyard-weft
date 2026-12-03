```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change to `_lym/landing/summary.md` (the replaced Design decisions bullet).

**LOW**
- **Changed text:** `_lym/landing/summary.md`, "Design decisions", the new `smoke_prebootstrap_integration_test.go` bullet (lines 27-29).
- **Summary:** all three new lines break the under-120-characters-per-line convention.
- **Evidence:** they measure 124, 127 and 125 characters after the list marker or indent. The prose rule is "A line of 120 characters breaks the rule; 119 passes". None of them passes the limit only because of a single code span or identifier, so the exemption does not apply. Line 28 also has no internal clause break; splitting it into shorter sentences or lines would fix it. The neighbouring line 26 (124 characters) was already over the limit and is outside this change.

I found no contradiction with the summary's intro (its two status pane warnings), the other Design decisions bullets, or Merge danger. No other statement of the removed "No other test..." claim appears in the summary.

Tool calls:
- `awk` line lengths of `_lym/landing/summary.md` lines 23-34: my context showed the edited text but not exact line lengths.

I created no throwaway repositories.

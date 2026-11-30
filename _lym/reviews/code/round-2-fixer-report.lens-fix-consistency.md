```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 change set (commit 986661329 and the `_lym/landing/summary.md` bullet).

1. **LOW.** Changed text: the doc comment of `timeToFinalize` in `internal/landingshed/finalize_gather.go`, "It reports 0 for a run at Finalize."
   - **Summary:** the sentence is unqualified, but an overdue run at Finalize reports false, not 0.
   - **Evidence:** the `spent > medians[current]+window` check returns `0, false` before the new `at == finalize` return, and the new `AtFinalizeOverdue` row pins `0, false`. The comment's later "It also reports false for an overdue run" only partly qualifies it. Wording such as "It reports 0 for a run at Finalize that is not overdue." would agree with both.

Nothing else disagrees:
- The `gatherBatch` doc, `doc.go`, `PATTERN-landing.md`, `template.yaml` and the replaced design bullet in the summary match the code.
- The summary's Behaviour and estimate sections still hold.
- `landinggather.go` filters no run by row, so a run at Finalize does reach the estimate.
- The `PATTERN-daemon-wakeups.md` entry is unaffected.
- The shorter descriptions (`finalize.go`, `config.go`, the role file, the recipe comments, `docs/overview.md`) say "estimated to reach Finalize within" that time and do not mention the at-Finalize case. I do not count this, since arriving now falls within that time.

Tool calls:
- One `cat` of `internal/loomcli/landinggather.go` plus a grep of `pattern/PATTERN-daemon-wakeups.md`: my context had neither file's text, only grep hits.

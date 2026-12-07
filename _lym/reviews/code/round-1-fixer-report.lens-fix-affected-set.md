```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the round-1 fix's set-based findings.

Unchecked: F4. Its set, the notifications `format_notification` formats in psmux `src/control.rs` at `05764f18`, is not in this repository, and I did not fetch the source, so the six added names rest on the review. F5's psmux claims likewise rest on the review.

No findings.

- F1: the replay's five calls match the review's list for `repairNames`, and the schedule count 150 + 90 + 12 = 252 matches the new runs.
- F2: the non-test Go search finds two `set-hook` calls (`windowsize.go:135`, `ownwindow.go:332`) and no `pipe-pane` or `wait-for` tmux call. The report and summary both cover the two.
- F3: both derivations are rewritten, and the figures that depend on them (16, 84) are unchanged.
- F7: no old path or stale `250 ` figure remains in the index, the study folder or the summary.

Tool calls:
1. Grep of non-test Go for `set-hook`, `pipe-pane`, `wait-for` and control attach: my context's earlier search matched quoted literals only.
2. Grep of the index, study folder and summary for old paths and stale claims: my context lacked a search after the edits.
3. Grep of `adoptPaneGenerationLocked` and related functions: my context lacked their bodies, to check F1's call set. The output covered only the first of them in part.

I created no throwaway repositories.

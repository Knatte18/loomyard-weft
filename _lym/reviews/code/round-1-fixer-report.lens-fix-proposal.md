```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that were carried out as proposed (F1, F2, F3, F5, F6, F7); F4 was fixed differently and is outside this lens.

1. **MEDIUM** — F2, the new `carriedCapKillLine` (`internal/gatecli/tierrun.go`).
   - **Problem:** its way forward, "re-run the same command, or raise that session's cap, reed.pane_memory_max_mib for an agent pane", does not work for the pane that hit the kill. Raising the key leaves that pane's scope at the old cap, so a re-run carries the same `memory.max` and is killed again.
   - **Evidence:** `internal/reedengine/template_posix.yaml:11` says of `pane_memory_max_mib` that "an edit reaches panes launched after it". The line never says the re-run must come from a newly launched pane. The review's proposed wording, "raising that session's cap", carries the same gap.

No other findings for F1, F2's reporting and no-rerun behaviour, F3, F5, F6 or F7.

Tool calls: none; the inherited context was enough.

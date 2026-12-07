```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set against its surroundings.

1. **LOW** — `internal/shuttleengine/claudeengine/doc.go`, the status line paragraph. It still says "A launch's cache is removed when its ledger entry is pruned" and states no other removal. The fix added `sweepStatusLineCaches`, which also removes any file in `statusline/` older than the pruning age on each stamp. `recordLaunch`'s doc (`sessionledger.go:124-125`) states both removals, so the package doc is the twin left unchanged.

2. **LOW** — `_lym/landing/summary.md`, `## Tests`. The `TestClaude_RecordStatusLineStampsTheLedger` bullet names only "pruning a launch removes its cache while a live launch's stays". The test now also asserts that an old orphan file with no ledger entry is removed. The same file's "Pruning" bullet was updated for the sweep, but this one was not.

Throwaway repositories created: none.

Tool calls:
- grep for status line cache mentions across `.go` and `.md`: my context did not show which other docs describe the cache.
- Read the `doc.go` status line paragraph and the `claudecli/cli.go` statusline help: neither was in my context.

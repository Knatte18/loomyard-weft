```yaml
lens: fix-code-consistency
outcome: reported
```

no findings

Lens fix-code-consistency, reported as asked. I made one search, and it covered every sibling the changed probe touches.

- `probeScript` has one caller. `internal/tenting/tenting.go:762` passes the new third argument, so the script's argument layout agrees with it.
- The `Check` and `probeScript` docs agree with the skip.
- The hub test comment and its `want` agree with the skip.
- The `docs/research` line that says the approved policy "is older than the shipped agent" reports a past trial and is not part of this change.
- No stale `$found` or `IFS=$nl` is left.

Tool calls:
1. grep over `internal` and `docs` for `probeScript`, the wording the fix changed, and the removed shell variables. My context did not hold the tree outside the files the fixer read.

I created no throwaway repositories.

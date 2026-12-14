```yaml
lens: fix-claims
outcome: reported
```

Task: checked the claims in the fix's added and rewritten plan text against the code at HEAD.

no findings

Tool calls:
- Grep of `serveRuns` callers and `updater.leave`/`connected` in `internal/farmserve`: my context lacked whether card 5's watch in `serveRuns` could run with no updater.
- Grep of `startScriptRun` in `internal/gatecli/pair.go`: my context lacked whether a fetched build is probed and left unverified, as card 8's new bullet says.

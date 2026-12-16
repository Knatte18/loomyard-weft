```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of any code the fix changed (lens fix-code-correctness).

no findings

The change set holds no code, test or signature change. It is two edits to `_lym/landing/summary.md`: the stale `brokerKeepWarmCap` bullet under `## To check by hand` was removed, and "The package was not timed after the last cut." became "The package was not timed on a quiet host after the last cut." So there are no branches to step through, no callers to check and no added tests.

Tool calls made: none.

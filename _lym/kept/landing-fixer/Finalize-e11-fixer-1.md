verdict: fixed

## Parent changes

## Fixes

- fd2bd6522 — fixed `TestOverview_RealFilePassesCheck`: the task's own `PATTERN-github-auth` index line had 417 characters of rule text, over the 280 cap. The line now states the guarded `internal/pullrequest` import in 279 characters and links a new background file, `pattern/PATTERN-github-auth.md`, which holds the full rules. `lym gate test --tier 2 ./internal/pattern` passes, 70 of 70.

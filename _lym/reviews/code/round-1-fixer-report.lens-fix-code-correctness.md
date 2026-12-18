```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

The fix changed comments, the `Long` help string and one test name. It added or changed no code branch, signature or assertion, so there was nothing to run step by step.

- **Test rename:** `TestRunCmd_FocusFlag` became `TestRunCmd_FlagsReachSpec` in the declaration and the doc comment. The only remaining references are in dated research data under `docs/research/speed/*/data/` (`.tsv` and `.json` snapshots). They record past runs and are not callers.
- **Help-size cap:** the `lym gate test --guards ./internal/shuttlecli ./cmd/lym` run passed with 0 failures. That run includes the `cmd/lym` clitree test, which checks the `maxLongBytes` cap on `Long`.
- **Moved header text:** `cli.go` no longer carries the six `--skill`, died and anchor lines. `run.go`'s header now holds the skill-loading, skill-skipping and anchor-refusal lines, and the died/api-error sentence is back in `Long`. The skill-retry line matches `settleLoadTurn` as the review describes it.

Throwaway repositories created: none.

Tool calls beyond the context:
1. `grep -rn "TestRunCmd_FocusFlag"` over the worktree, excluding `.git`, `.lym` and `_lym`. I used it to find stale references to the old test name, which my context did not show.

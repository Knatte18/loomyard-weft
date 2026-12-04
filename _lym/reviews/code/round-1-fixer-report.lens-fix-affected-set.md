```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the F1 and F2 fixes.

Unchecked findings: none.

- **LOW** — `internal/gatecli/tierrun_test.go`, the `NuGetRestoreError` row of `TestFailedRunLabel`.
  - The changed row sets only `restoreOnFarm: true`, so no test holds the local-run wording, which is the case F2 reported broken.
  - With the `if end.restoreOnFarm` guard in `internal/gatecli/closing.go` removed, so `--host local` is always appended, the row's `want` still matches. The red check inverted the guard and did not try removing it.
  - The review's F2 `fix` calls a local row "optional and not required by the test-economy rule". The rubric's "broke before" clause is the only ground for raising it.

Set coverage otherwise holds:

- **F1:** the grep found the old "so it was not rerun" label clause in no remaining `.go` or `.md` file outside the excluded paths (`.scratch`, `.lym`, `docs/research`). The one "was not rerun" hit, `tierrun_test.go:132`, is an unrelated assertion message.
- **F2, label sites:** `closing.go:173` and the test literal at `tierrun_test.go:753` are the only "farm still lacks" sites.
- **F2, host writers:** the only non-test writer of a run record's `Host` that the search showed in `internal/gatecli` is `farmattempt.go:477`, on the farm result. The local rerun after a farm attempt therefore reads as not on the farm. The budget rerun appends its log to the first result (`budget.go:259`) and keeps that result's record.

Tool calls (2 of 6):

1. Grep for the old and new label wording across `.go` and `.md`: the context held only a narrower prose search.
2. Grep for record `Host` writers and for `checkBudget` result handling in `internal/gatecli`: the context had not shown `budget.go` or every `Host` use.

I created no throwaway repositories.

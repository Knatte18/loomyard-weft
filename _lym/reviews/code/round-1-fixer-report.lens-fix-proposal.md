```yaml
lens: fix-proposal
outcome: reported
```

No findings.

The only remaining references to `TestRunCmd_FocusFlag` are in dated research data under `docs/research/speed/`. Those files are snapshots of one run, so they are not stale in a way a reader would act on. The rename (F4) breaks nothing else.

- **F1:** The new sentence "A session that died stalled on an API error ends died, deathCause api-error." sits right after the sentence about an unknown model ending in outcome `api-error`. The two cases are different, one outcome `api-error` and one outcome `died` with a deathCause, and the wording keeps them apart. The gate passed with `./cmd/lym`, so the Long help stays within its byte cap.
- **F2/F3:** The run.go header lines match what the review says `settleLoadTurn` does. I found no case where the corrected skill-retry line is wrong.

Tool calls made:
1. `grep -rn "TestRunCmd_FocusFlag"` over the worktree (excluding `.git`, `.lym` and `_lym`). My context had no search for other references to the old test name.

I created no throwaway repositories.

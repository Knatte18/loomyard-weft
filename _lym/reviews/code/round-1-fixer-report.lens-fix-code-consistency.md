```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its callers, tests, docs and the sets each finding covers.

Findings whose set I left unchecked: none.

1. **LOW**: `internal/shuttleengine/relaunch.go`, the new stopped-record ending; the twin comment on `handleGatedBoundary` at `internal/shuttleengine/wait.go:613-615` was not updated.
   - The comment says a re-prompt to a strand that takes no keys resumes the session in a fresh strand, and that the re-prompt "counts as a delivered re-prompt". It names only a refused or failed resume as ending the loop.
   - With a terminal record, `relaunchForReprompt` now returns `finished=true`: both strands are removed, no attempt is counted and `Wait` returns died.

The other sets agree:
- **F1:** `run.go` is 1906 lines and `wait.go` 2206, both matching their ratchet entries. No other changed production file is over the cap.
- **F2:** the report preamble and its index entry are the only two places that state the fixed count, and they agree.
- **F3:** no relaunch write still goes through `updateState`; its remaining callers set notice offsets, flags, `PromptOffset`, `Started` or `Outcome`. The `relaunch.go` doc comment and the test's doc comment match the code.

Outside my scope, not a finding: `stopOutcome` leaves the record `running` when all output files exist. An outside stop of such a gated run therefore still leads to a relaunch, and the new row had to remove the output file to reach the terminal state.

I created no throwaway repositories.

Tool calls:
- `git diff --numstat` and `wc -l`: the full list of changed files and their lengths was not in context.
- grep for the fault slug, study name and old counts: only the two edited doc sites had been read.
- grep for record writers, relaunch symbols and "fresh strand": the non-test callers and docs across `internal`, `docs` and `pattern` had not all been listed.
- `doc.go` and `wait.go:70-84`: the package doc and the `Wait` comment on gate resume were not in context.

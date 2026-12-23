```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 fix (the count fallback to `CountsLoweredBy` removed, plus its docs and summary).

Sets left unchecked: none. F1 is the only finding, and I searched for sites that describe or use the fallback.

1. **LOW**: `internal/gatecli/ratchet.go`, `riseOrigins` now leaves a count's source empty, while its twin `lackedBaselineCommit` still credits any count rise to `baseline.CountsLoweredBy`.
   - **Evidence:** `ratchet.go:342` sets `commit := baseline.CountsLoweredBy` for every non-CPU rise. `CostFindingLine` in `internal/gateslot/budgetrecord.go` then prints `this branch lacks c4, the landing that set that baseline`.
   - **Case:** in F1's own example (an old record, only git calls lowered at `c4`, processes rise, branch lacks `c4`), one line now says both that `c4` set "that baseline" and that the processes baseline was measured "at a landing the record does not name". It also advises merging the parent branch for a figure `c4` did not set.
   - **Scope:** the misattribution in `lackedBaselineCommit` predates this fix, and F1 did not ask to change it. The fix only makes the two clauses visibly disagree. I did not check whether it also predates the task's branch.

The other sites agree with the fix:
- the `riseOrigins` doc comment;
- `internal/gateslot/doc.go:280-286`;
- `internal/gatecli/doc.go:896-901`;
- the help text at `internal/gatecli/budgetdoc.go:103-105`;
- `_lym/landing/summary.md:47-49`.

Tool calls:
- One grep for the fallback's wording and the origin types across code, docs and the summary, since my context held only a narrower symbol grep.
- One read of `budgetdoc.go` and `budgetrecord.go` around the help text, the `RiseOrigin` docs and the finding renderer, since my context held only `sourceText`.

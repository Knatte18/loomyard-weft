```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1 proposal as the fixer carried it out. One finding.

**MEDIUM: the same finding line can still credit a count's baseline to the landing that lowered another count.**

- **Changed text:** `internal/gatecli/ratchet.go`, the removed count fallback in `riseOrigins`, and `_lym/landing/summary.md` ("a finding says the record does not name where that count's baseline was measured").
- **Case:** take the review's own pre-change record (30 processes, 40 git calls), where `c4` lowers only the git calls. A branch that lacks `c4` then rises in processes.
  - `lackedBaselineCommit` still takes `baseline.CountsLoweredBy` for any count rise (`ratchet.go:342`).
  - `CostFindingLine` then prints `; this branch lacks c4, the landing that set that baseline` (`internal/gateslot/budgetrecord.go:292`).
  - The same line goes on with `; the processes baseline was measured in tier0 at a landing the record does not name`.
- **Effect:** the line contradicts itself. Its first clause makes the wrong claim the review called "worse than none".
- **Scope:** the proposal changes only the origin clause. With a known source (processes from `c1`, git calls lowered by `c4`), the two clauses already disagreed before this fix.
- **Possible remedy:** keep `LackedCommit` driving the merge way forward, and reword line 292 so it does not say `c4` set that baseline, for example "the landing that lowered a baseline of this package".

The rest of the proposal holds. A new or raised baseline names a source for every count, so a nil source arises only on older records. `sourceText` renders an empty source correctly, and the CPU fallback is kept per machine.

Extra tool calls:
- A grep for readers of `.Source`, `sourceText` and `LackedCommit`: my context did not show who else prints the landing.
- A read of `internal/gateslot/budgetrecord.go:276-317`: my context had only `sourceText` and the lines after it, not how the two clauses join.

I created no throwaway repository.

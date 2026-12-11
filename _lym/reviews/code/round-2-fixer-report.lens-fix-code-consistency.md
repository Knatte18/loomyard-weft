```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix for consistency (fix-code-consistency lens).

Findings whose set I left unchecked: none. F1 rests on one comment, and I re-ran its timing-claim search across `internal`. F2 is a `decision` finding and was not fixed.

**[MEDIUM] The new comment at `internal/loomcli/raddlewiring.go:249` describes behaviour that `FileRaddle` does not always have**
- Changed text: `// The filing write releases the filed tasks,` followed by `// so a filed task's run may already have started when the parent reads this warning.`
- Problem: the comment says without condition that the filing write releases the filed tasks. `FileRaddle`'s own doc and code say that only happens when `f.ReleaseParts` is set, and even then not for parked parts.
- Evidence:
  - `internal/boardengine/raddlefile.go:106-107`: "With f.ReleaseParts the write releases every part that stands under no park, and a parked part stays draft; without it every part is filed draft."
  - `internal/boardengine/raddlefile.go:155-158`: the code returns `raddleFiled{released: ...}` only when `f.ReleaseParts` is true. Otherwise it returns `nil, nil`, so the tasks stay draft.
  - In the beam-shape case the parts are draft when this `File` seam sends the warning. A separate `ReleaseParts` seam (`raddlewiring.go:263`) releases them later.
- Suggested change: make the clause conditional, for example "The filing write may release the filed tasks". The second line already says "may", so it can stay as it is. The ruling's point still holds: a run can start before the parent reads the warning.

The twin search found nothing else to change. Every other "before the run starts" hit says when the steps are due, not when the parent hears of them:
- `internal/boardengine/doc.go:502`
- `internal/boardengine/outsidesteps.go:3`, `:53` and `:76`
- `internal/boardcli/doc.go:79`

The review says those need no change.

I created no throwaway repositories.

Tool calls:
1. grep for timing claims across `internal`: to find twins of the changed comment, which my context did not hold.
2. grep for "warning" in `raddlefile.go` and `loomshed`: to find other comments about when the warning is sent.
3. Read `internal/boardengine/raddlefile.go:100-174`: to check whether the filing write always releases, since my context held only `unparkedParts` and the start of `ReleaseRaddleParts`.

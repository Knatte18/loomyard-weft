```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

I found no wrong results, broken callers or vacuous tests. The deps the rule verb now uses (`liveStrands`, `notify`, `implementerSeam`, `programName`) are wired in the production builder. Both users of `RecordedRulings` were updated, and `RulingText` renders the same bytes `RecordedRulings` reads back. I found two wording defects in the changed instructions.

1. **LOW**, `contracts/stencils/burler/burler-step-review.md`, the new in-scope sentence, against the closing lines in `priorFindingsBlock` (`internal/burlerengine/prompt.go`).
   - The stencil narrows a finding only for a ruling "whose premise the code bears out", which requires the code to confirm the premise.
   - The Go block narrows unless "the code shows the premise false".
   - A ruling with no checkable premise, such as "accept the gap" or "leave the origin read unbuilt", would not narrow under the stencil but would under the block.
   - Wording such as "and whose premise the code does not show false" would agree with the block.

2. **LOW**, `internal/burlerengine/prompt.go`, "When the code shows the premise false, do not narrow the finding: carry all it asks, …".
   - The line applies to every prior finding.
   - Take an ordinary finding the fixer already built in full, with a listed ruling on it whose premise is false. "Carry all it asks" tells the reviewer to carry work that is already done, rather than resolve it.
   - "Carry all the code does not yet do" avoids this.

Tool calls:
- One grep over `internal/loomcli/decisioncmd.go` and `decision.go` for the deps builder: my context did not show whether the rule verb gets the notice deps in production.

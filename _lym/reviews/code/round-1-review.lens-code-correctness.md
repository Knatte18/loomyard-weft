```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over commit 67b0384b6, which changes only `contracts/stencils/burler/burler-review-format.md`.

What I traced, function or branch by branch:

- **`renderReviewFormat` (`internal/burlerengine/prompt.go:110`)** renders the edited stencil through `fillInstruction` with nil values and nil optional markers.
  - The added bullet (`burler-review-format.md:41-44`) holds no `{{` action, so the template parse and fill come out the same as at the base.
  - The output is the old text plus the bullet, and the previous sibling now ends in `;` instead of `.`.
  - The error path is unchanged, since the diff adds no template action that could fail to fill.
  - Correct.
- **`composeReviewPrompt` and `composeFixPrompt` (`prompt.go:174`, `prompt.go:219`)** put the rendered format into the reviewer's and the fixer's instruction files.
  - Both carry the new bullet.
  - No code path changed.
  - Correct.
- **The bullet's claims, checked against the code it describes:**
  - "tenter, for one, refuses a start whose policy grants reach a login file": `internal/tenting/tenting.go:513-515` (the `emptyLoginFile` doc) and `pattern/PATTERN-lym-files.md:183` both say this.
    The refusal itself is in the external tenter binary, which I did not read; my context holds only lym's account of it.
  - "the agent policy grants ... lym's temp root": `internal/tenting/agentpolicy/grants.yaml:140` grants `path: "${lym_temp}"`, and `tenting.go:448-455` fills `lym_temp` from `lymtemp.ProcessRoot`.
    The claim holds.
  - "a file that stands in for a login file never lies under a root the agent policy grants": this matches the code, since `emptyLoginFile` (`tenting.go:516-517`) creates the file in the system temp directory, not under lym's temp root.
- **Markdown list structure:** the new bullet sits at the same two-space nesting as its siblings (`burler-review-format.md:35-44`), so the list renders as one more nested item.
  Correct.

Findings: none. The diff changes no executable code, and every claim the bullet makes agrees with the code it describes.

Tool calls: none.

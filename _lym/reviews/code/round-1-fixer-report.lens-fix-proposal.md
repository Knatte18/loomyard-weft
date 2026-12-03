```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out as proposed (F1, F2, F3, F5; F4 was fixed differently, so it is outside this lens).

no findings

- **F1:** the two scoped Notes rules agree with the exception stated under Tasks, and I built no case where they widen it.
- **F2:** the same rows still assert which Step 4 fragment renders. Only the check on static prose is gone.
- **F3:** `render_test.go` builds the frontmatter from the constant, and the new text adds no `: ` that would break the YAML scalar.
- **F5:** the spec asks for one word naming what breaks, and `instructions` is one word. It does not describe the creel slug parser well, but I found no single word in the spec's terms that is clearly better.

Tool calls:
- One grep for "blast radius" in `internal/summaryparser` and `contracts/specs`, because my context did not show the rules for that value that F5 depends on.

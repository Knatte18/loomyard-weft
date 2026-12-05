```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens over the change set.

No findings.

- `glossary.md` line 6 and `glossary-core.md` line 8 now say the same thing: a change to a term changes its core line, and a settled term in everyday use also gets a core line.
- The autonomy line's `for full` marking in `glossary-core.md` matches the full glossary, where `full autonomy` bans unattended mode and overnight mode and `autonomy` bans only autopilot. `summary.md` line 29 was updated to say so.
- The cross-references to the core in `doc.go:5-6`, `shipped.go:40-63`, `render_test.go:785` and `:806`, and `PATTERN-heddle-instructions.md:13` still hold. They name the core file or `glossaryCoreText` and make no claim about the changed text.
- The `cli.go` doc comment above `resolvePersistentPreRun` ("the group itself and the glossary verb resolve nothing") still fits the narrowed condition. The command's `Long` text ("Every verb but glossary runs from a code worktree") agrees too.

Out of scope: the Discussion stencil lives outside this repository and I did not read it. The review says it adds settled terms to `glossary.md` only. That is the review's own F2 premise, and the fix handled it by adding the rule to the two glossary files.

Tool calls (1 of 6):
1. `grep` for `glossary-core`, `glossaryCoreText` and "settled term" across the worktree's `.go` and `.md` files, to find sibling references. My context had only the files the fixer edited.

No throwaway repositories created.

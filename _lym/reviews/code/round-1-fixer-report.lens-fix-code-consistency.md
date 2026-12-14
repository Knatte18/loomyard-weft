```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked the F1 and F2 fixes for agreement with sibling callers, tests and docs.

Findings whose set I left unchecked: none.

- **LOW**: the change description, `_lym/landing/summary.md:7` and `:9`, was not updated with the F1 rule.
  - Line 7 says `gitTagListsOnly` "now also passes one with no tag-writing option and no operand."
  - Line 9 lists what still keeps a call mutating: a tag-writing option and an unparsed short-option cluster.
  - Since F1, a word the shell may split also keeps a call mutating outside list mode. `git tag --sort=$X` has no tag-writing option and no written operand, yet counts.
  - The twin statements in `internal/burlerengine/doc.go` and on `gitTagListsOnly` do carry the exception.

The code and tests agree:
- `gitTagListsOnly` has one caller, and it passes `invocation.splitting`.
- My search for other statements of the `git tag` rule in `.go` and `.md` files outside `_lym` found nothing stale.
- The `mutatingGitCommands` comment and the `TestFirstMutatingGitCommand` comment still hold.

Throwaway repositories created: none.

Tool calls:
- grep for "git tag", `gitTagListsOnly` and "list mode" across `.go` and `.md` files: my context only showed matches inside `burlerengine`.
- grep of `_lym/landing/summary.md`: my context had not read the file.

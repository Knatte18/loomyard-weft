```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed.

**MEDIUM** — `internal/typescriptimpact/derive_test.go`, row `TsconfigExtendingAMissingFile_Whole`: the expected `Fallback` pins Linux's OS error text and path form, so the row would likely fail on Windows.

- The row wants `cannot read web/missing.json: open {worktree}/web/missing.json: no such file or directory`, and `{worktree}` is replaced with `filepath.ToSlash(worktree)`.
- On Windows, a `*PathError` for a missing file reads `The system cannot find the file specified.`, and the path it carries uses backslashes. Neither would match. This follows from Go's stdlib behaviour; I did not run it on Windows.
- The repository does account for Windows test runs: `internal/dotnetimpact/derive_test.go` generates no subtest there for its lock rows, the rows whose expected text it borrowed this `{worktree}` pattern from.
- The review's F2 asked only that `Fallback` open with `cannot read web/missing.json: `. A prefix check for this row would be portable.

I found nothing else:

- **Unterminated template:** `readTemplate` resets to a position past the backtick or `}`, so lexing always advances. This also holds for a trailing `\` and for a template left open after a substitution.
- **Unterminated block comment:** it emits `/`, then lexes `*` as punctuation, so it also advances.
- **Spread guard:** `...obj.require('x')` still counts as a property access, and `[...require('./x')]` now yields `./x`.
- **Red check:** the three new reader rows, the missing-tsconfig row and `TestDeriveCards/WorkspacesRoot_Whole` each failed with their code broken.

No further tool calls, and no throwaway repositories created.

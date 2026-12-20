```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers each finding's whole set.

Findings left unchecked for their set: none.

LOW: `internal/quarrycli/move.go:39`, the `move` command's `Short` (F12's set)
- The text still reads "move a declaration or a span of lines to another file without retyping it", with no "or within one".
- F12's fix added that phrase to both edit rules in `internal/shellguard/rows.go:82,86` and to `internal/editdirective/doc.go:12`.
- Both edit-directive stencils, the file header (`move.go:2`), the `cli.go` group help and `docs/overview.md:1493` carry it too, so the `Short` shown in `lym quarry --help` is the one summary that omits it.

No other findings.

Tool calls (all searches or reads my context did not show):
1. Grep for "another file" wording: the twin sites of F12 across stencils, docs and code.
2. Grep for descriptions of quarry as read-only: the twins of F9 and F1 outside the files already read.
3. Read `internal/quarrycli/cli.go` lines 1-80: the group help and header were not in context.
4. Grep for read-only allowances naming `lym quarry` and for twins of the move help wording: not in context.

I created no throwaway repositories.

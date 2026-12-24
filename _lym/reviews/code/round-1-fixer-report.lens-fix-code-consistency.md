```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fixer's change set against its sibling docs, comments and finding sets.

Sets left unchecked: none for F2, F3, F5, F6 and F9. F1's twin search covered only `rewriteengine` and `docs/overview.md`. F4, F7 and F8 rest on the spec text already in context.

1. MEDIUM: `contracts/specs/rewrite-coordinator-spec.md`, `## A checker`, steps 4 and 6.
   - Step 4 covers every note ("each note of `check`" … "Format such a file"), including a note that a file's formatter would change code.
   - A checker therefore formats that file in step 4, step 5's `check` reports `more than comments and docstrings changed`, and step 4's last sentence says to "put back every change of code".
   - Step 6 then says to format the same file after the last `check`.
   - Step 4 needs to leave those files to step 6.

2. LOW: `internal/sourceformat/format_test.go`, file header.
   - It still says the file covers "the in-process Go formatter, and the notes a missing or undeclared formatting program leaves".
   - The table now also runs a real `rustfmt` and checks which files it rewrites, under which config, and the note for a failed file.

No other findings. The searches showed no leftover text saying `rustfmt` follows modules, no `gate.format` description on the formatting side that was missed, and no remaining "which a lead hands it".

Calls made (4):
- grep for `gate.format` descriptions: my context held only the sites the review named.
- grep for `rustfmt` and put-back text: needed to find other sentences on modules.
- grep for `.scratch/rewrite`, check-help and lead hand-over references: needed to find callers outside the files read.
- grep of `rewriteengine` docs and the area around `rewrite check` in `docs/overview.md`: neither file was in context.

No throwaway repository was created.

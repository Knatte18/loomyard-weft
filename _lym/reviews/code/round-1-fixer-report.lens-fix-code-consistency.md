```yaml
lens: fix-code-consistency
outcome: reported
```

No findings above LOW. The fix covers every site of its sets except one twin comment.

**LOW — `internal/sourceformat/step.go:42` was left as it was.**
- Changed text: F3's rewording of `Outcome.Notes` (`format.go:105`) and `Format` (`format.go:123`).
- The twin comment on the step report's `Notes` field still reads "Notes name each language or file whose formatting was skipped or failed".
- That is the same one-note-per-language wording F3 corrected, and `step.go:81` copies `outcome.Notes` straight into the report. A reader would notice that it disagrees with `format.go:105`.

**Sets checked, no gaps:**
- **F2 (PATH-fallback wording):** The grep for `.venv`/PATH phrasing finds the corrected text at `ruff.go:56`, `doc.go:14`, `docs/languages.md:196` and `summary.md`, and they agree. No other doc or code comment in the repo states the old "no `.venv` beside any of those" condition.
- **F2 (unrelated hits):** `internal/gatecli/doc.go:403` and `docs/python-hub.md` mention a missing `.venv` for gate and pair behaviour, not the formatter, so they need no change.
- **F2 (test coverage):** `ruff_test.go` has one row for the PATH fallback with a root `.venv` that has no manifest. It was red before the `ruff.go` change.
- **F1:** The review leaves the older Windows-skip subtests out of scope, and the fixer left them alone. Their skips are untouched.

**Not checked:** `internal/langtable/languages.yaml`, apart from a grep hit unrelated to the formatter. The ruff row's formatter description, if the yaml has one, was not read.

**Tool calls:**
1. A repo-wide grep for `.venv`/PATH/fresh-worktree wording, to find F2 docs and comments outside the four files named. My context held only those four.
2. A grep in `internal/sourceformat` and `internal/langtable` for note-per-language wording, to find twins of F3's two comments. My context held only `format.go`.

I created no throwaway repositories.

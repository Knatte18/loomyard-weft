# Fit a research task's follow-up note slug within the board's limit

The darn report passage told the writer of a `research` task to file its follow-up note under the task's slug
followed by `-decisions`.
The board refuses slugs over `boardengine.MaxSlugLength`, so a long task slug gave a prescribed slug that could not
be filed, and the writer picked one of its own.

`internal/darnengine` now computes the slug (`followupNoteSlug`) and fills it into
`contracts/stencils/darn/darn-fragment-report.md` as `{{.followup_slug}}`, to be used exactly as written.

Closes #456

## Design decisions

- A slug that fits stays the task slug followed by `-decisions`.
- A longer one is cut at a rune boundary, trailing hyphens are trimmed, and six hex digits of the SHA-256 of the whole
  task slug go before `-decisions`.
  The hash keeps task slugs that share their cut from naming, and so rewriting, one note.
- The slug is derived from the task slug alone, so every spawn of a task names the same note.
- Task slugs get no tighter cap; only the note's slug is shortened.
- Anything looking a note up by task slug plus `-decisions` will not find a shortened one.

## To check by hand

- Clash of cut note slugs, in `followupNoteSlug` (`internal/darnengine/spec.go`):
  cutting alone would give distinct task slugs one note slug, or give a task its own slug as its note's.
  Check that the hash tail settles this to your satisfaction.

## Merge danger

**Door:** two-way
**Blast radius:** darn

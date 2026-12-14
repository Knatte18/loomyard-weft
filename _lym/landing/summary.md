# Fit a research task's follow-up note slug within the slug limit

The darn writer's report passage told a writer on a `research` task to file its follow-up note under the task's slug followed by `-decisions`.
Every slug over 22 characters then produced a note slug over `boardengine.MaxSlugLength` (32), which the board refuses,
so the writer filed the note under a slug of its own choosing, and a later spawn could not find the note to rewrite it.

## Changes

- `internal/darnengine/spec.go`: `followupNoteSlug` computes the note's slug.
  When the task slug plus `-decisions` would pass `boardengine.MaxSlugLength`, it cuts the task slug to fit and trims any trailing hyphen, so the result holds no doubled hyphen.
  `reportPassage` fills the result into the new `followup_slug` marker.
- `contracts/stencils/darn/darn-fragment-report.md`: the passage names the computed slug and tells the writer to use it exactly as written, in place of describing how to build it.
- `internal/darnengine/doc.go`: the package doc states how the note's slug is formed.
- `internal/darnengine/spec_test.go`: the report row also checks the short slug's note slug, `fix-the-thing-decisions`.
  A new row checks a 32-character slug whose cut ends in a hyphen: it must render `measure-gate-time-per-decisions`.
  The new row fails on the previous code, whose passage names no slug.

## Design decisions

- The fix cuts the suffixed slug rather than capping task slugs: a cap would refuse task slugs the board accepts today, for the sake of one note.
- The cut is deterministic, so every spawn of the same task names the same note and rewrites it.
- Go computes the slug rather than the stencil describing a truncation rule, so the writer never does the arithmetic itself.

## Open risks

- Two long research task slugs that share their first 22 characters map to the same note slug, so the second task's writer rewrites the first task's note.
  No hash tail is added, to keep the note slug readable; such a prefix clash between research tasks is unlikely.

## Merge danger

**Door:** two-way
**Blast radius:** darn

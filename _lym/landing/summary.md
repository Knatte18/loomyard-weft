# Resumed webster Master gets recorded batches' digest lists in its prompt

A webster Master resumed after an earlier session recorded every batch `done` forks nothing, so it reads no digest.
Its summary contract still asks for each batch's scope guard deviations, pattern departures and renames.
Before this change the progress section carried only each batch's status and its departures, so such a summary reported the rest as unknown even though the run state held them.

## What changes

- `RenderProgress` in `internal/websterengine/render.go` now puts three indented lines under each terminal batch that has a recorded digest:
  `scope guard deviations`, `pattern departures` and `renames`, with `none` for an empty list.
  A rename renders as `old -> new (reason)`.
  The old inline `(pattern departures: …)` suffix is replaced by its own indented line.
  A terminal batch whose record has no digest keeps the bare status line.
- `contracts/stencils/webster/webster-template-master.md` explains the indented lines under `## Progress so far`.
  Its summary contract now asks for renames as well as deviations and departures.
  It tells the Master to take a batch's lists from the digest when this session recorded the batch, and from the progress lines when the batch was already `done` before the resume.

## Design decisions

- The issue offered three routes: render the digests into the prompt, add a `lym webster` verb that prints them, or have Go write the lists into the summary.
  This change renders them into the prompt because the progress section already reads each batch's persisted record, so it adds no verb and no second summary writer.
  It also leaves the Master's rule to read only the prompt, the overview and its digests unchanged.
- A batch with an empty list shows `none` rather than dropping the line.
  For deviations, `none` is the scope guard's result the summary must report.

## Tests

`TestRenderBatchLists` in `internal/websterengine/template_test.go` has a row that replaces the old departures-only row.
It pins the progress text for a done batch with deviations, departures and two renames, and for a done batch whose digest lists none of them.
The row fails on the merge base, which rendered neither deviations nor renames.

## Merge danger

**Door:** two-way
**Blast radius:** webster

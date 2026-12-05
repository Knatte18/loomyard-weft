# reportengine: bound the board read of a one-slug landed listing

`report landed --slug <derived slug>` and its `--extract` took tens of seconds for older derived slugs:
12.2 s for `agent-builds-trimpath` and 41.6 s for `drift-child-error-in-halt`, as timed before this change.
The cost was parsing every board commit in the slug's span for the time join in `readLandings`.
This change reads the board only as far as the join needs, so both paths stop paying for the span's later history.
No timing was taken after the change, so the speedup is not measured here.

## What changes

- `boardhistory.go`: `readBoardHistory` is split into `listBoardHistory`, which lists the first-parent commits and reads none,
  and `readNext` and `readRest`, which read them oldest first, each once.
  `doneAfter` now reads on only until it finds the first commit after a window's opening at which the slug reads done, and returns an error.
- `landings.go`: `joinTime` asks for a window's close only once the window holds an unclaimed chain commit (`windowCommit`).
  Under `joinOnly` the read ends once every such window has found its close; a mapped landing keeps the kind of no labels, and no labels are read.
  Without `joinOnly` the rest of the history is still read, so a full report behaves as before.
- `Options.joinSlug` is set by `ListLanded` for a one-slug listing.
  `joinTime` then maps another slug's window only when `mayClaim` says it can claim a commit one of the listed slug's windows claims.
  `mayClaim` reads no board: a window cannot reach a commit before its opening, nor one behind an earlier unclaimed commit that is no newer.
  So the clash check against other slugs' windows survives without reading their board history.

## Design decisions

- The `--extract` path keeps its derived landing join.
  The change bounds the join's board read instead of skipping the join on that path.
- The bound is meant to change none of the listed slug's landings over its span.
  It does change other slugs' landings in a one-slug listing: one that only an unmapped window could claim is left unmapped.
  That difference exists only under `joinSlug`; a listing of every slug maps them as before.
- `doc.go` and the `ListLanded`, `joinOnly` and `joinSlug` comments state the new bound.

## To check

- Time `lym report landed --slug agent-builds-trimpath` and `--slug drift-child-error-in-halt`, with and without `--extract`, on the real history.
  Neither run was done here.
- Check that a one-slug listing still finds a time-join clash caused by another slug's window.
  `TestListLanded` now covers the clash, in `landed_test.go`, and the reduction in board reads, in the same file.
  Confirm the `mayClaim` argument holds for chains where commits are claimed by an exact join.

Closes nothing on the issue tracker.

## Merge danger

**Door:** two-way
**Blast radius:** reportengine

# Document why area sessions stay hub-wide and what resumes unnarrowed

Three behaviours of narrowed area sessions were undocumented or documented with the wrong reason.
This change words them in the area paragraph of `docs/overview.md` and in the doc comments next to the code.
No behaviour changes.

## What changes

- **Strands stored before the area was on.**
  A strand stored before its hub's area was turned on, or by a binary without the session verb, resumes unnarrowed.
  It keeps the area's whole domain until it is launched afresh.
  Revival-time wrapping is not built.
- **Prime sessions stay hub-wide.**
  The old reason, that the prime has no pair to narrow to, is replaced by the real one:
  a prime session's verbs create, start, land and remove the hub's worktrees and act across them, so they need the hub's domain.
  The reason is now in the `docs/overview.md` area paragraph and in the comments on `NarrowsToPair`,
  the `areaengine` package doc and `hubWideRoles` in `internal/areacli/session.go`.
- **The Bolt checkout grant.**
  `SessionPlaces.Bolt` is granted whole with write.
  The doc comment and `docs/overview.md` now say a narrowed session can still rewrite the config, stencils, specs and board
  that hub-wide sessions read from the Bolt checkout.

## Design decisions

- Each gap is accepted and documented rather than closed, so no grant or narrowing rule changes.
- Possible later work, not done here:
  wrap only the provider line in the revival filter by storing it apart from the session-end tail;
  narrow prime roles that start no strand and touch no other worktree, such as intake and triage;
  grant the Bolt checkout read and execute only, with write on the subpaths sessions write, found through `fabriclayout` and `lymdirs`.

## To check by hand

- The `SessionPlaces.Bolt` doc comment in `internal/areaengine/session.go` lists the config, stencils, specs and board.
  Check that the list matches what `docs/overview.md` says for the same grant.

Nothing was run by hand beyond the diff; only comments and documentation change.

## Merge danger

**Door:** two-way
**Blast radius:** docs

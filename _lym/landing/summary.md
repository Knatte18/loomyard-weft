# Document the accepted limits of area session narrowing

Inside a closed area, a session of a task worktree narrows its Landlock domain to its pair, while other sessions keep the area's whole domain.
This change documents three accepted limits of that narrowing; it changes no behaviour.

- **Prime sessions stay hub-wide.**
  `NarrowsToPair`'s doc comment, the `internal/areaengine` package doc and the area paragraph of `docs/overview.md` now give the reason:
  a prime session's verbs create, start, land and remove the hub's task worktrees and act across them, so they need the hub's domain.
  The earlier reason, that the prime has no task pair to narrow to, described the case rather than justifying it.
- **Stored strands resume unnarrowed.**
  The overview now says that a strand stored before its hub's area was turned on, or by a binary without the session verb,
  resumes unnarrowed until it is launched afresh.
  The gap is accepted: a revived strand is not wrapped in the session verb at revival.
- **The Bolt checkout grant stays whole with write.**
  `SessionPlaces.Bolt`'s doc comment, the package doc and the overview already said that a narrowed session can rewrite
  the config, stencils, specs and board that hub-wide sessions read from the Bolt checkout, so they are unchanged.

## Merge danger

**Door:** two-way
**Blast radius:** docs

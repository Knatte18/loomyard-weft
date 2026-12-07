# The autonomy module offers draft releases to the orch, releasing none

At `beam.autonomy: full` the autonomy module's release pass released every unparked draft task on its own.
Drafts the operator held back for a reason, such as one waiting on a research report, the farm or a disabled engine,
went out within seconds, and went out again when set back to draft.
A draft stands as a draft for a reason, so each release now takes the orch's judgement.

## What changes

- **The release pass becomes an offer pass** (`internal/autonomyengine/release.go`).
  It writes no release and no `depends_on`.
  For each releasable draft task, or each project with its draft members, it mails the orch one
  `[autonomy] draft-offer <slug>:` line.
  The forward file names what each task depends on,
  and the running or released tasks that share a module label with it.
  That second list leaves out a task it already depends on,
  and one that waits on the draft directly or through other entries, which would make a cycle.
  A draft qualifies as before: under no park and under the module's worktree.
  A project's members are offered only together,
  except in a done project, a beam project or the `board.bundled_fixes_project` project, where each goes on its own.
  A project's own level must now also give the orch the release.
  The `released <slug>:` line and the event for a refused release are gone.
- **No offer every tick.**
  The relay record gains an `offered` map from each offer's slug to a fingerprint of its entries.
  An offer goes out again only once one of its entries changes, such as its body, labels or `depends_on`.
  A park set and lifted that leaves the entries as they were brings no new offer.
  A slug leaves the map once the board no longer holds it as a draft task or a project with draft members,
  so a draft that stops qualifying for a while is not mailed again unchanged.
  An offer that does not reach the orch stays out of the map, so the next tick retries it.
- **New item kind `draft-offer`** maps to the `release-draft` settlement row.
  Its stencil, `contracts/stencils/autonomy/autonomy-kind-draft-offer.md`,
  has the orch release a draft only when its body records no operator hold.
  A hold is an `Operator decision` passage that keeps the entry waiting, a wait on the farm or another machine,
  or a wait on a disabled tool.
  A held draft is left untouched, with the hold reported.
  Before a release, the orch sets `depends_on`: it keeps the existing entries,
  adds the open tasks the draft must wait on, and orders drafts that share a module label.
- **Settlement table:** the `release-draft` row's `full` cell is now `orch`, not `lym`,
  and its text names the offer and the hold rule.
- **Wording:** the overview, the triage lines and stencils, the orch's triage rules and the board policy
  now say that drafts, those triage makes included, reach the orch as draft offers.
  The orch's Slack rules take a landing notice as their example of a status line.

## Design decisions

- The offer goes through the module's existing dispatch,
  so it carries the orch instruction frame and is recorded as a hub event like every other item.
- The module suggests no wait between drafts offered in the same tick: an offer releases nothing.
  The orch orders the drafts it releases.
- The fingerprint hashes the entries' full stored records rather than their `revised` stamp,
  since a status change or a park does not move `revised`.

## Tests

- `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull` replaces the release test.
  Over a real board and creel store, it checks that every draft stays draft and that the module writes no `depends_on`.
  It checks the offers in order: an unchanged tick repeats none, a `depends_on` change brings a new offer,
  a project waits for its own level, and a draft whose level drops and returns is not offered again.
  It also checks the forward file's verdict and lines.
- `TestDisposition_ByKindAndLevel` pins the `draft-offer` kind's verdict at each level,
  and `TestDecide_ActionRows` pins the changed row.

## Merge danger

**Door:** one-way
**Blast radius:** autonomy

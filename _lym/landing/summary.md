# The autonomy module offers draft releases to the orch, releasing none

At `beam.autonomy: full` the autonomy module's release pass released every unparked draft task on its own.
Drafts the operator held back for a reason, such as one waiting on a research report, the farm or a disabled engine, went out within seconds,
and went out again when set back to draft.
A draft stands as a draft for a reason, so a judge must read each release: the orch now does.

## What changes

- **Release pass becomes an offer pass** (`internal/autonomyengine/release.go`).
  The pass writes no release and no `depends_on`.
  For each releasable draft task, or each project with its draft members, it mails the orch one `[autonomy] draft-offer <slug>:` line.
  The forward file names what each task depends on,
  and the running or released tasks that share a module label with it and that it does not already wait on.
  Which drafts qualify is unchanged: under no park, under the module's worktree, and a project's members only together.
- **No offer every tick.**
  The relay record gains an `offered` map from each offer's slug to a fingerprint of its entries.
  An offer goes out again only once one of its entries changes, its body, labels, `depends_on` or park included.
  An entry that stops qualifying leaves the map.
  An offer that does not reach the orch stays out of the map, so the next tick retries it.
- **New item kind `draft-offer`** maps to the `release-draft` settlement row.
  Its stencil, `contracts/stencils/autonomy/autonomy-kind-draft-offer.md`, has the orch release a draft only when its body records no operator hold.
  It counts three cases as a hold: an `Operator decision` passage that keeps the entry waiting,
  a wait on the farm or another machine, and a wait on a disabled tool.
  A held draft is left untouched, with the hold reported.
- **Settlement table**: the `release-draft` row's `full` cell is now `orch`, not `lym`, and its text names the offer and the hold rule.
  The overview's rendered table follows.
- **Triage wording**: the triage line, the triage agent's template, the orch's triage rules and the board policy now say that drafts come back as the module's draft offers.
  They no longer say that lym releases them.
  Triage at `full` still makes draft tasks, and those reach the orch through the same offers.

## Design decisions

- The offer is a forward item through the module's existing dispatch, so it carries the orch instruction frame and is recorded as a hub event like every other item.
- The module no longer suggests a wait on drafts offered earlier in the same tick: an offer releases nothing, so a sibling offer is not yet a task that runs.
  The orch orders the drafts it releases together.
- The fingerprint hashes the entries' full stored records rather than their `revised` stamp, since a status change, a `depends_on` change or a park does not move `revised`.

## Tests

- `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull` replaces the release test.
  Over a real board and creel store, it checks that every draft stays draft after three ticks and that the module writes no `depends_on`.
  It checks the offers in order: the second tick repeats none, and a `depends_on` change and level changes bring new offers.
  It also checks the forward file's verdict and lines.
  On the old code the drafts are released, so it fails there.
- `TestDisposition_ByKindAndLevel` pins the `draft-offer` kind's verdict at each level, and `TestDecide_ActionRows` pins the changed row.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy

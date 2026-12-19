---
round: 2
focus:
  - "`madeWorktreeAnchorRel` in internal/lymcwd/lymcwd.go: which directories directly in a subdirectory-anchored hub have no anchor marker by construction (the `_bolt` checkout, a records sibling whose code worktree is already gone), and does each resolve as its callers need (internal/reedcli/barpush.go, internal/gatecli/farmthrottle.go, `resolveWarpLocation` in internal/fabriccli/fabric.go)?"
  - "A code worktree with no records sibling, as a create killed between the two checkouts in internal/fabriccore/add.go leaves: what do `CodeWorktrees` and `PairCompleteAt` (internal/fabricengine/codeworktrees.go), the walks in internal/hubreconcile/walk.go, hub-wide config writes (internal/configcli/hubwide.go), `taskWorktreeComplete` (internal/battencli/wire.go), internal/battencli/leftoverpairs.go, internal/pairteardown/leftover.go and `Teardown.taskLocation` (internal/pairteardown/teardown.go) do with it, and can `lym fabric remove` complete for it end to end?"
  - "The not-recorded refusal message in internal/lymcwd/lymcwd.go: can its way forward be followed, and is its wording true, when the records sibling directory is absent and when the marker file exists but is blank?"
  - "Callers of `NamedWorktree` that act on a worktree already on disk (`DobbyGeometry` and `namedDobbyBeamDir` in internal/hubgeom/dobbygeom.go, `drivenDescriber` in internal/beamcli/dobbyagents.go): where do they place files for an unmarked worktree on a subdirectory-anchored hub, measured against what the decision record asks?"
  - "Do _lym/landing/summary.md and the package doc in internal/lymcwd/lymcwd.go state what the code does, including which resolves now refuse and what a hub with the older `-HUB` suffix gets?"
---

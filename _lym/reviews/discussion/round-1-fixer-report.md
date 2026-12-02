---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed motif in-module entry discussion -> discussion.model, run after a cross-module pass that moves flat loom.discussion_<leaf> names straight to nested motif.discussion paths, fails on a file holding both a scalar discussion and a flat discussion_max_bounces: the flat lands under the scalar the pass just put at motif.discussion, and MoveKeys errors on a non-mapping value on a new path (internal/yamlengine/move.go doc). It would also drop a scalar against an existing motif.discussion mapping, since the new path is set. Instead the cross-module table moves a scalar loom.discussion straight to motif.discussion.model, and each flat loom.discussion_<leaf> to the same flat name in motif. Motif's in-module table takes over loom's flat discussion_* entries and nests them, so jacquard and motif follow one rule."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The configengine case is not a row of configengine's TestLoad_LayerStack. That test already asserts the unknown-key warning per layer and the local refusal on a generic module (internal/configengine/layers_test.go:590-600), so a row there covers no new behaviour. What is new is loom's template lacking the discussion block, so the criterion names tier0 rows of loomengine's TestLoadConfig_Loads and TestLoadConfig_Refuses (internal/loomengine/config_test.go:208,797). The loom recipe tests are named and tier0, each opening with tiergate.Require(t, 0): TestDiscussionTable, TestPlanTable, TestPartsTable, TestPartsPlanTable and TestLoadTapestryConfig."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Round 1 fixer-report — discussion

Every change is to `_lym/discussion/decision-record.md`.
F7 is a `decision` finding held by the parent and is left out.

## Changes

- **F1** (fixed):
  - D2 says the pass creates an absent target file at the old file's layer when it has a value to move:
    the hub base as the header-only base plus the moved units, the worktree file, or the local file.
    This holds on every site, a clone and `lym fabric reconcile` included.
  - D3 makes the hub `tapestry.yaml` a stub only once its values are written to `jacquard.yaml`.
  - The Constraints bullet on the new modules' hub base files now says the seed runs inside each module's own turn (`configsync.go:515-530`), after the pass, and finds the file the pass created.
  - A new tier0 `configsync` `ReconcileHubWideAt` acceptance row runs with `SeedDefaults` off on a board dir holding a tuned `tapestry.yaml`, and asserts the value loads from `jacquard`.
- **F2** (fixed): D2 says the pass moves leaf by leaf.
  It expands an area entry to the old file's leaves and calls `MoveKeys` with that leaf table.
  An old leaf is dropped only when the same new leaf path is set.
  D4 applies the same rule to settings blocks.
  The walk fixture now has a hub `motif.yaml` holding a different `discussion.reviewer_fan`, beside a hub `loom.yaml` block holding `reviewer_fan` and `max_bounces`.
  It expects the new `reviewer_fan` to win and `max_bounces` to move.
- **F3** (fixed):
  - D4 names the read callers that move in memory with `MoveRunSettings`: `checkProfiles`, and the run seed's `PrepareRunSettings` and `LayerRunSettings` calls in `internal/battencli/runsettings.go`, reached from `seamchild.go`.
  - `PrepareRunSettings` itself moves nothing and refuses an old name, so the board write through `validateRunSettings` refuses it.
  - D5 names that refusal.
  - The `configreg` criterion asserts the refusal on `PrepareRunSettings` and the move on `checkProfiles`.
  - A new `battencli` `TestPrepareRunSettings` row asserts the move on the seed path.
- **F4** (fixed differently, reason in the frontmatter):
  - D1 drops the bare `discussion` entry from `loom`'s table.
  - D2 moves a scalar `loom.discussion` to `motif.discussion.model`, and keeps the flat names flat for `motif`'s in-module table to nest.
  - The fixture's worktree `loom.yaml` holds a scalar `discussion: opus` and a flat `discussion_max_bounces`, and expects `motif.discussion.model` to be `opus`.
- **F5** (fixed): D3 adds every file the pass creates, rewrites or removes to `snapshotConfig` and `restoreConfig`.
  It names `snapshotBoardConfig` as the restore of `lym config reconcile --layer default --apply`.
  That function covers the whole board config dir.
- **F6** (fixed):
  - D3 names `lym config reconcile --layer default --apply`, run from the prime worktree, as the only remover of the stub, and makes `reconcileDefaultLayer` remove it.
  - D5's warnings and Bound name that command for the default layer, and `lym config reconcile --apply` for the worktree and local layers.
  - D7 and the Auto-mode bullet now match.
- **F8** (fixed): D2 says the pass reports each file it creates, rewrites or removes, and each moved line, in the reconcile's results.
  The walk's hub commit, each worktree commit and the moved-keys notice carry them.
- **F9** (fixed): D3 says an emptied hub `loom.yaml` becomes the header-only base, as does a worktree `loom.yaml` that is the strict base in a checkout with no board dir.
  An emptied worktree `loom.yaml` over a hub base, or an emptied `loom.local.yaml`, is removed.
  The fixture's hub `loom.yaml` holds only a `discussion:` block and is asserted header-only.
- **F10** (fixed): D7 adds the Layers rule (a move table across modules) and the Local files section (removal of a local file a move emptied).
  The PATTERN Review criterion names both.
- **F11** (fixed differently, reason in the frontmatter): the loom load criterion names tier0 rows of `TestLoadConfig_Loads` and `TestLoadConfig_Refuses`.
  The recipe-test criterion names its tier0 tests.
- **F12** (fixed): Constraints bullet 1 says the file move runs only in `configsync` and the walk.
  It adds that `configreg`'s settings-block reads apply the same table in memory without writing (D4).
- **F13** (fixed): D2 and D5's Bound replace the list with every call of `configsync.ReconcileAll` and `configsync.ReconcileHubWideAt`.
  They name the single-pair reconcile among the sites.

No test was added or changed; the target is a decision record, so no red-check applies and the round has no gate.

## Self-check

- fix-consistency, MEDIUM, D4 gave settings blocks no order for the cross-module table ahead of module tables: fixed (D4 now runs it first in a block, as in files).
- fix-consistency, LOW, and fix-claims, LOW (merged), the Constraints sentence "the only one they write" overreached: fixed (it now says the clone and `lym fabric reconcile` seed no per-worktree module's hub file).
- fix-claims, LOW, `loomengine`'s `TestLoadConfig_*` lacks a board-dir base and log capture for the warning row: fixed (the criterion says the rows add both where the test lacks them).
- fix-proposal, MEDIUM, `checkProfiles` is also the write check of a `lym config profiles` set, so an in-memory move there would accept an old name on write: fixed (D4 has that set refuse an old cross-module name before `CheckLoad`, D5 lists it, and the `configreg` criterion asserts it).
- fix-way-forward, LOW, no criterion drove the seed path's in-memory move: fixed (a tier0 row of `battencli`'s `TestPrepareRunSettings`).

## Disputed

None.

## Deferred

None.

## Rulings

None.

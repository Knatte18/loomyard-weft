---
verdict: BLOCKING
findings:
  - id: N1
    severity: BLOCKING
    class: consistency
    location: _lym/plan/09-hubreconcile-walk.md:41
    summary: "Card 9's failed-walk step asserts that after the failed walk no jacquard.local.yaml holds the value, but the same test's first walk already moved the pair's tapestry.local.yaml plan.timeout_min 30 into the pair's jacquard.local.yaml (the card asserts the pair loads plan.timeout_min 30), so that file exists and holds 30 whatever the restore does; the re-created tapestry.local.yaml repeats that leaf, which the pass drops as already set and writes nothing for, so the assertion fails on correct code and no restore of a created file is pinned"
    fix: "In 09-hubreconcile-walk.md, in the paragraph of the Intent that opens 'A last step', add that the test removes the pair's jacquard.local.yaml (the first walk created it) before it writes the new tapestry.local.yaml, so the pass creates jacquard.local.yaml afresh in the failing walk. Replace the clause 'no `jacquard.local.yaml` holds the value' with 'the pair has no jacquard.local.yaml file'. Keep the rest of the step, the unparsable weaver.yaml included. This pins both restore branches: snapshotConfig records an absent registered-module local file as nil (internal/hubreconcile/walk.go:626-631 and 649-651), and restoreConfig removes a nil entry and rewrites a recorded one (walk.go:664-672). Card 1 states the drop rule the current wording trips on: MoveBetween drops an old leaf whose new path is set, so nothing is written into the existing file. No target or verify line changes, so the plan-gate overlay is not needed. Unverified: that the step still fails once restoreConfig is broken; with the restore gone tapestry.local.yaml stays removed and the first assertion fails, but no run of that test was made."
  - id: C1
    severity: LOW
    class: design
    location: _lym/plan/04-jacquard-motif-modules.md:126
    carries: F2
    summary: "The named sites of F2 are fixed, but Card 4's repository search still leaves out runprofile#ReinterpretJacquardBlocks: its doc comment (internal/runprofile/reinterpret.go:105-106) names loom.discussion and the rewrote line it builds (reinterpret.go:168-170) prints 'without loom.discussion', yet after Card 4 the derived block also leaves out module motif, and neither the targets nor the card's stated exemptions cover the function"
    fix: "In 04-jacquard-motif-modules.md, add the Edit target `internal/runprofile#ReinterpretJacquardBlocks` after `internal/runprofile#jacquardSettings` (line 126); a member beside a member of the same file passes redundant-file-target. In the runprofile paragraph of the Intent, say that its doc comment and its rewrote line name both loom.discussion and module motif as what the derived jacquard block leaves out, since jacquardSettings now leaves out both. TestReinterpretJacquardBlocks needs no change for the new wording: its wantRewrote holds only the opening of each line (internal/runprofile/reinterpret_test.go:31-32 and 47-100), and the card already edits that test. Checked with `lym loom validate-plan --overlay`: the overlay with the target added reports only the baseline's one informational finding."
prior:
  - id: F1
    status: resolved
    answer: "Card 4's Create list holds no runprofile constant, and its runprofile paragraph names the module through loomengine.MotifModule. go list -deps ./internal/loomengine lists neither internal/runprofile nor internal/configreg, and runprofile imports no loomengine today, so the import makes no cycle."
  - id: F2
    status: open
    answer: "The three sites it named are now targets, and plan.go is covered by the card's file-comment sentence. The same search still misses runprofile#ReinterpretJacquardBlocks, carried as C1 at LOW."
  - id: F3
    status: resolved
    answer: "weaver is registered without HubWide (internal/configreg/configreg.go:184), ReconcileAll reaches its worktree file in its own turn (internal/configsync/configsync.go:234), and an unparsable file fails yamlengine.Prune there, after the pass has run at the head of the call. The walk then restores through failRestoringConfig (walk.go:408). The new assertion defect in that step is N1."
  - id: F4
    status: resolved
    answer: "Settled by the added entry 'Added after Discussion (parent, 2026-12-02): F4: editor saves refuse a moved-away key too'. Card 8 carries the check in editOne's worktree path and in copyStagedToHub."
  - id: F5
    status: resolved
    answer: "Card 7 opens each line the pass reports with the old file's path, as moveOldKeys does (configsync.go:271-275)."
  - id: F6
    status: resolved
    answer: "Card 7 routes every module turn's read through pendingFiles, so a dry run judges the document the pass would leave. I traced the hub base, worktree and local layers and found no value reported as both moved and removed."
  - id: F7
    status: resolved
    answer: "Card 5 holds the prose-only targets, and Card 4 keeps the recipe yamls, stencils.go and the Go files."
---

### [BLOCKING] Card 9's failed-walk step asserts a jacquard.local.yaml the first walk already created

**Location:** `_lym/plan/09-hubreconcile-walk.md:41`

**Issue:** The step sets up a failing walk and asserts the D3 restore.
The walk does fail where the card says: `weaver` is a per-worktree module, and its unparsable worktree file fails the prune in its own turn after the pass.
The restore of `tapestry.local.yaml` is therefore reached and pinned.
The second clause cannot hold.
The test's first walk moves the pair's `tapestry.local.yaml` leaf `plan.timeout_min: 30` into `jacquard.local.yaml`, and the card asserts a pair load returns that value.
The step then writes a new `tapestry.local.yaml` with the same leaf.
The pass finds the new path set and drops the old leaf, so it writes nothing into the existing file.
After the failed walk the pair still holds the first walk's `jacquard.local.yaml`, with 30 in it.
A correct implementation fails the clause, and the restore of a file the pass created, the nil-prior branch of `restoreConfig`, is not pinned.
This is a regression of the fix to F3, on a hunk the changes file lists.

### [LOW] Card 4's repository search still leaves out runprofile's ReinterpretJacquardBlocks

**Location:** `_lym/plan/04-jacquard-motif-modules.md:126`

**Issue:** This carries F2.
The three sites F2 named are targets now, and `plan.go` is covered by the card's file-comment sentence.
The search the card gives still finds `internal/runprofile/reinterpret.go:106`, the doc comment of `ReinterpretJacquardBlocks`, which names `loom.discussion`.
The rewrote line the function builds, at lines 168-170, prints `without loom.discussion`.
Card 4 changes what the derived block leaves out, since `jacquardSettings` now drops module `motif` as well, so both texts turn incomplete.
The function is no target, and the card's exemptions name no such hit.

## Focus answers

- **Card 4, runprofile and the module constant.**
  `jacquardSettings` names `motif` through `loomengine.MotifModule`, and no card creates a runprofile constant.
  The import is cycle-free, as F1 records.
  No card declares a second module-name constant.
  `retiredTapestryModule` is the one new literal, `discussionAskParentModule` is bound to `loomengine.MotifModule`, and Card 6's `RetiredModules` derives its names from `CrossMoves`.
  The existing `"loom"` constants in runprofile, loomcli and loomengine stay as they are, and the plan changes none of them.
  `weaverengine` imports no loomengine, so its messages keep naming the module as text, as they do for `tapestry` today.
- **Card 4's repository search.**
  I ran the card's search and mapped each hit to its enclosing declaration.
  Every hit is a target, a stated exemption, a file-comment sentence, or text that names no config key.
  The last group holds the `discussion:` fan, colour and skill entries in the lenses, reed and agent templates, the `commit discussion:` and `validate discussion:` strings, and the `discussion::g1` strand name.
  One hit is outside all of these, `ReinterpretJacquardBlocks`, which is C1.
  The regex misses a call that passes the literal `"tapestry"` as an argument.
  Each such call site is named in Card 4's Readers paragraph: `perchHardCap`, `withTapestry`, `validatePartsCmd`, `loomConfigOf`, `websterInFlightWarnings`, `pairImplementer`, `implementerSetting`, `resolvePlainGateClosure` and `planLensesSet`.
  Outside Card 4's roots, `pattern/PATTERN-config-layers.md` is Card 7's and `docs/overview.md` is Card 5's.
  Both `seedLoomConfigWithFriction` helpers are targets.
- **Card 9's failed-walk step.**
  The file it breaks is read, the walk fails, and the restore runs.
  `snapshotConfig` covers the unregistered `tapestry` module's local file only through Card 9's addition, since it lists registered modules' local files alone, so the step pins a real gap.
  The one defect is N1.
- **Card 7's reported lines.**
  Every line opens with the old file's path.
  A dry run cannot report one value as both moved and removed, since each module's turn reads the document the pass leaves.
- **D5 across Cards 2, 6 and 8.**
  The focus names Card 9 for this; the editor saves are in Card 8 now, and the walk has no write path.
  Every place a person or agent writes a key either refuses a moved-away name or is not a write:
  `lym config <module> --set` at every layer through `Set` (Card 2); a local editor save through `ValidateLocal`, which `configengine.Edit` runs over the saved file (edit.go:204);
  a worktree or default-layer editor save through Card 8's `refuseMovedAwayEdit`;
  a profiles set and a profiles editor save through `CheckWrite` in `setChecked` and `checkHubModule` (Cards 6 and 8);
  a board `run_settings` write through `PrepareRunSettings`, a recipe reference through `CheckSettingKey` (Card 6), and `lym config tapestry` through `CheckModuleName` (Card 8).
  `--unset` removes a key and is the way forward the load's warning names, so it stays open.

## Rejected

- Card 8's `refuseMovedAwayEdit` (`08-configcli-old-names.md:42`) refuses a saved document that holds a moved-away key it held before the edit too.
  `refuseDefaultDeniedEdit` (`internal/configcli/hubwide.go:350-375`) passes an unchanged key.
  The refusal's way forward names only `lym config <new module>`, which leaves the stray old block in place, so a file holding one cannot be saved until a reconcile or an `--unset`.
  Card 2's `ValidateLocal` message names the reconcile; Card 8's does not.
  MEDIUM, below the incremental bar of BLOCKING only.
  A fix would name `lym config reconcile --apply`, with `--layer default` from the prime for the default layer, or pass a key the save leaves unchanged.
- Card 7 (`07-configsync-cross-pass.md:48`) does not say which of the two results a moved leaf's line sits on, the old file's or the new file's.
  On both, the walk's mail repeats the line, since `reconcileWorktree` and `reconcileHubWide` append every applied result's `Moved`.
  LOW, below the bar.
  A fix would put the line on the old file's result alone.
- Card 4's `TestLoadMotifConfig` (`04-jacquard-motif-modules.md:311`) plans rows for a refused advisor shape, which `TestLoadConfig_Refuses` already holds (`internal/loomengine/config_test.go:833-843`), and `LoadConfig` now reaches the same checks through `LoadMotifConfig`.
  LOW, test economy, below the bar.
  A fix would merge its hub-value and local-override rows into the edited `TestLoadConfig_Loads` and drop the new function.

## Focus departures

- The focus entries cite cards by the numbers of the plan before Card 5 (`jacquard-motif-prose`) was inserted:
  "Card 6 (`_lym/plan/06-configsync-cross-pass.md`)", "Card 8 (`_lym/plan/08-hubreconcile-walk.md`)" and "Cards 2, 6 and 9 against D5".
  Those files no longer exist under those names.
  I read each entry by its subject: configsync is Card 7, hubreconcile is Card 9, and the D5 write paths are Cards 2, 6 and 8.
  No question went unanswered.

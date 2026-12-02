---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: handler
    location: _lym/plan/04-jacquard-motif-modules.md:21
    summary: "Card 4 creates runprofile#motifModule = \"motif\", a second declaration of the module name loomengine.MotifModule already declares, which breaks PATTERN-code-conventions (one named constant, declared once and referenced everywhere)"
    fix: "In 04-jacquard-motif-modules.md, delete the Create line `plan:internal/runprofile#motifModule`. In the runprofile paragraph of the Intent, replace the sentence ending in `motifModule names the module` with one saying jacquardSettings names the module through loomengine.MotifModule, which runprofile imports. Verified: `go list -deps ./internal/loomengine` lists neither internal/runprofile nor internal/configreg, so the import makes no cycle. An overlay of this change together with F2's target additions on `lym loom validate-plan --overlay` reports nothing beyond the baseline's one informational finding."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:affected-set
    location: _lym/plan/04-jacquard-motif-modules.md:168
    summary: "Card 4's repository search leaves out sites its change breaks or leaves stale: loomcli's TestSpecFor_FillsRunIdentityForSelf, loomcli's own seedLoomConfigWithFriction, and the plan.go file comment that names tapestry.plan.lenses"
    fix: "In 04-jacquard-motif-modules.md, add two Edit targets after `internal/loomcli#TestWriterFixerOn`: `internal/loomcli#TestSpecFor_FillsRunIdentityForSelf` and `internal/loomcli#seedLoomConfigWithFriction`. Both are in package loomcli, and the plan-gate overlay passes. In the Tests paragraph of the Intent: (a) TestSpecFor_FillsRunIdentityForSelf (internal/loomcli/specfill_test.go:54-66) unmarshals ConfigTemplate() into loomengine.Config, so with Config.Discussion tagged yaml:\"-\" it must take the Discussion perch's expected soft cap from MotifConfigTemplate()'s discussion.max_bounces, which loomReviewBudget's fallback now reads. Whether the test still fails once loomReviewBudget's motif fallback is broken is unverified. (b) seedLoomConfigWithFriction (internal/loomcli/wiring_test.go:82-93) moves its discussion: block out of loom.yaml into a motif.yaml it writes beside it, as the card already says of the webstercli helper of the same name. In the loomengine paragraph, add plan.go to the file comments that follow (plan.go:16 and :19 name tapestry.plan.lenses). Add no target for it: the card already edits plan.go through internal/loomengine#PlanTable, and a file target beside that member fails redundant-file-target."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/08-hubreconcile-walk.md:41
    summary: "Card 8's failed-walk step breaks the walk with an unparsable worktree drift.yaml, but drift is hub-wide and ReconcileAll never reads its worktree file, so the walk does not fail and the D3 restore the step asserts is never reached"
    fix: "In 08-hubreconcile-walk.md, replace `such as drift.yaml` in the last step with the worktree file of a per-worktree module the cross pass does not read, such as weaver.yaml (registered without HubWide at internal/configreg/configreg.go:184). Commit it unparsable in the pair the way the existing failed-walk step commits its broken loom.yaml (internal/hubreconcile/ensure_integration_test.go:1430). ReconcileAll reads that file in weaver's own turn, after the cross pass has moved tapestry.local.yaml, so the walk fails and the restore runs."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:guard-reach
    location: _lym/plan/02-configengine-cross-moves.md:33
    summary: "D5 says every place a person or agent writes a key refuses an old name, but an editor save of lym config loom at the worktree layer, or at --layer default through copyStagedToHub, can write a discussion: block into loom.yaml; the save only warns and the value is silently ignored"
    fix: "The parent rules on D5's reach, and the plan follows. (a) Accept: editor saves at the worktree and default layers stay unrefused, since the load warns and names the reconcile that moves the value. Record this as an Added after Discussion entry. (b) Refuse: a card adds a check after the save in configcli's worktree editor path and in copyStagedToHub (internal/configcli/hubwide.go:502-531). It refuses a saved key that configengine.MovedAwayName answers, names the new full key and restores the file. The load itself keeps warning, as D5's bound requires."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/06-configsync-cross-pass.md:44
    summary: "Card 6's cross-pass Moved lines leave out the file, but Result.Moved's contract says each line names the file (internal/configsync/configsync.go:87), as moveOldKeys's lines do (:271), so the walk's mail over several worktrees cannot say which file moved"
    fix: "In 06-configsync-cross-pass.md's Intent, open each line the pass reports with the path of the old file, as moveOldKeys does: `<old file> moved tapestry.plan.max_bounces to jacquard.plan.max_bounces`, and `<old file> dropped loom.discussion.reviewer_fan, since motif.discussion.reviewer_fan is set`. Card 8's mail assertions and Card 6's line assertions match these lines as contained text, so they still hold."
  - id: F6
    severity: LOW
    class: design
    origin: handler
    location: _lym/plan/06-configsync-cross-pass.md:45
    summary: "In a dry run the pass writes nothing, so loom's own turn under PruneUnknown, and the forced local prune, read the unmoved file and report the discussion keys as Removed. The dry-run envelope then reports the same values as both moved and removed"
    fix: "In 06-configsync-cross-pass.md, say that in a dry run each module's turn judges the document the pass would leave: the pass hands its rewritten old-file bytes to the module loop of the same call in memory, and the loop reads those bytes in place of disk, which already holds for an apply. Extend the dry-run row of TestReconcileHubWideAt_MovesAcrossModules to assert that loom's result reports no Removed path under discussion."
  - id: F7
    severity: LOW
    class: design
    origin: handler
    location: _lym/plan/04-jacquard-motif-modules.md:230
    summary: "Card 4 bundles prose-only targets that no gate needs in the same card, so its review unit is far larger than its build unit; the Shared Decisions justify bundling Go, tests and recipes only"
    fix: "Run `lym loom insert-card` to add a Prosa card after Card 4 that takes Card 4's prose-only targets: the contracts/stencils/loom/*.md files, contracts/specs/*.md, contracts/orchrole/orch-role.md, docs/overview.md and internal/heddleengine/glossary.md. Remove them from Card 4. Keep the recipe yamls, stencils.go and every Go file in Card 4: CheckSettingKey reads the recipes, and the key-name scan in internal/configreg/keynames_enforcement_test.go reads production Go string literals only."
---

### [BLOCKING] runprofile re-declares the motif module name

**Location:** `_lym/plan/04-jacquard-motif-modules.md:21`

**Issue:** Card 4 creates `const motifModule = "motif"` in runprofile beside `loomengine.MotifModule`, which the same card creates.
PATTERN-code-conventions requires one named constant, declared once and referenced everywhere.
The import is open to runprofile: loomengine's dependency set holds neither runprofile nor configreg, so runprofile can name `loomengine.MotifModule` with no cycle.
runprofile's existing `loomModule = "loom"` is older debt that this task does not touch.
It does not license a new duplicate.

### [MEDIUM] Card 4's enumeration misses two loomcli test sites and a file comment

**Location:** `_lym/plan/04-jacquard-motif-modules.md:168`

**Issue:** Focus item 1 asks for the instances Card 4's search finds outside its targets.
Three sites qualify:

- `TestSpecFor_FillsRunIdentityForSelf` (`internal/loomcli/specfill_test.go:54-66`). It derives each review row's expected cap from `ConfigTemplate()` unmarshalled into `loomengine.Config`. Once Discussion leaves that template, the Discussion row expects the run-wide 3 while `loomReviewBudget` reports motif's 2.
- loomcli's own `seedLoomConfigWithFriction` (`internal/loomcli/wiring_test.go:82-93`). It writes a `loom.yaml` holding a `discussion:` block and no `motif.yaml`. The card lists only the webstercli helper of that name.
- `plan.go`'s file comment (`internal/loomengine/plan.go:16,19`). It names `tapestry.plan.lenses`, and the card's list of file comments leaves it out.

The first two break the card's own tier0 gate.
The rest of the search's hits map onto listed members or are recipe names: the `tools/` tables, reportengine and consoletitle fixtures.
The card's stated exemption covers the arbitrary-key fixtures in seatengine, burlerengine, shuttleengine and shedadapters.

### [MEDIUM] Card 8's failed-walk input is a file the walk never reads

**Location:** `_lym/plan/08-hubreconcile-walk.md:41`

**Issue:** `drift` is registered hub-wide (`internal/configreg/configreg.go:161`).
`ReconcileAll` reconciles only the local file of a hub-wide module (`internal/configsync/configsync.go:228-242`).
A broken worktree `drift.yaml` therefore fails no walk, and the step's assertion that `tapestry.local.yaml` keeps its bytes fails instead.
The repo-invariants lens raised the same defect as BLOCKING because the card then fails its own batch gate.
The card names drift only as an example, so the fixer's one-word change closes it, and it is kept at MEDIUM.

### [MEDIUM] Editor saves at the worktree and default layers accept a cross-module old name

**Location:** `_lym/plan/02-configengine-cross-moves.md:33`

**Issue:** The cards refuse a moved-away key in `Set` at every layer and in the local rule.
An editor save at the worktree layer, or at the default layer through `copyStagedToHub`, is checked only by a load.
That load warns of a key the template lacks and passes (`internal/configengine/config.go:335-366`).
An in-module old name in the same save is refused by the load's `refuseMovedKeys` (`config.go:307-323`), so the two kinds of old name behave differently.
D5's list of write places does not name editor saves, and D5's bound forbids the load from refusing.
Only the parent can say whether a check after the save is in scope.

### [LOW] Cross-pass Moved lines do not name their file

**Location:** `_lym/plan/06-configsync-cross-pass.md:44`

**Issue:** `Result.Moved` is documented as one line per change, each naming the file and the full names, and `moveOldKeys` prefixes each line with the file path.
Card 6's lines leave out the file.
The walk mails the lines of every worktree as one notice, so a hub with several pairs gets lines it cannot place.

### [LOW] A dry run reports moved discussion keys as pruned

**Location:** `_lym/plan/06-configsync-cross-pass.md:45`

**Issue:** With `apply` false the pass writes nothing, and the module loop then reads the old files from disk.
`lym config reconcile` (PruneUnknown on) and the dry run of `reconcileDefaultLayer` report loom's `discussion.*` keys under Removed beside the cross results' moved lines.
The forced prune of a local file reports them the same way (`internal/configsync/configsync.go:242`, `:374`).
The operator's preview then says a value is both moved and removed, though D2's point is that no prune sees such a key.

### [LOW] Card 4 bundles prose that no gate needs in the card

**Location:** `_lym/plan/04-jacquard-motif-modules.md:230`

**Issue:** The Shared Decisions justify one card for the module switch, the block move, readers, recipes and tests, since any part alone breaks the tier0 gate.
The stencil, spec, orch-role, overview and glossary prose carries no such dependency.
The key-name scan reads production Go string literals only, and no test may pin stencil prose.
Splitting it into a Prosa card gives a reviewer a unit that is judged on wording alone.

## Rejected

- affected-set finding 2 (`internal/fabriccli/clone.go:122-129` records a removed `tapestry.yaml` as `KindFileWritten`): the clone already records a retired copy's deletion under that kind, and its own comment says so (`clone.go:118-121`). Card 6's removal follows that convention and adds no new mis-record.
- repo-invariants finding 1 at BLOCKING: the same defect as F3, kept once at MEDIUM. The input is named as an example, and the fix is one word of the card's text.

Focus entries, each driven:

- Card 4's repository search: F2. Every other hit is covered or exempt.
- The refusals of Cards 2, 5, 6, 7 and 9: reachable, with bounds stated. The one recurring unguarded site is F4.
- Card 7 against Card 6 and D3: consistent.
  - `RemoveRetiredStubs` is set only by `reconcileDefaultLayer`, which the prime guard bounds.
  - Every Decision and Constraint is carried by some card. The ordering decision is carried in the Shared Decisions.
- Card 3 against Card 4: Card 3 comes first and uses `git mv`, and Card 4 renames no symbol.
- Deleted or narrowed tests: no card deletes or empties a test file. The flipped rows in `TestProfilesCheckLoad` and battencli's `TestPrepareRunSettings` follow D4.
- Tier0 estimates: every card that adds or widens a tier0 test states seconds. The sum is about 2.2 s of 60 s.
- Verify lines: no card carries one, so no raw command exists.

---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D2
    summary: "The cross-module pass has no target file on several of the reconciles D2 names, so D3's stub rewrite can lose the hub's tuned tapestry values; the Constraint's claim that SeedDefaults seeds jacquard.yaml and motif.yaml before the pass contradicts D2's order"
    fix: "In D2, state that the cross-module pass creates an absent target file at the old file's layer when it has a value to move: the sparse hub base (header plus the moved units) in the board dir, the worktree file, or the local file. State that this holds on every site D2 lists, including clone (internal/fabriccli/clone.go:73) and lym fabric reconcile (internal/fabriccli/fabric.go:705), which call ReconcileHubWideAt without SeedDefaults. In D3, state that the hub tapestry.yaml becomes the stub only after its values are written to jacquard.yaml. Rewrite the Constraints bullet 'The new modules' hub base files' to match: the seed runs inside each module's own turn of ReconcileHubWideAt (internal/configsync/configsync.go:515-530), after the pass, so it finds the file the pass created; drop the claim that the seed comes first. Add a clone or lym fabric reconcile case on an unwalked hub holding a tuned tapestry.yaml to the acceptance criteria, as a row of the walk test or the configsync test, asserting the value loads from jacquard."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D2
    summary: A whole-area table entry (loom.discussion to motif.discussion, each tapestry area to jacquard) drops every old leaf once the new area holds any key, including leaves never set at the new path; D2 promises a drop only where the new path is set, and AC1's new-wins assertion has no new-path value in its fixture
    fix: "In D2, state that the cross-module table moves leaf by leaf: each old leaf goes to the same leaf path in the new module, and is dropped only when that leaf path is already set there. This differs from yamlengine.MoveKeys, which judges per table entry (internal/yamlengine/move.go:93-99), so a whole-area entry would drop the whole area. D2 should say the cross-module pass expands each area entry to its leaves first, or merges the area into the new one. In the first acceptance criterion, give the fixture a motif.discussion value at one leaf the old loom discussion block also holds, and a second old leaf the new block lacks: after the walk the first keeps the new value and the second is moved."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D4
    summary: D4 makes configreg.PrepareRunSettings move old names in memory, but the board's run_settings write validates through the same function (internal/boardcli/runsettings.go:223), so D5's refusal of an old name on a run_settings write cannot hold, and AC3 asks the one function to both refuse and accept tapestry.implementer
    fix: "In D4 and D5, name which callers move and which refuse. For example: the move runs only on the read paths (checkProfiles in internal/configreg/runsettings.go and the seed's LayerRunSettings, reached from internal/battencli/runsettings.go and internal/battenshed/seamchild.go), and the board's write path (validateRunSettings in internal/boardcli/runsettings.go) refuses an old cross-module name before it calls PrepareRunSettings, naming the new full key. In the configreg acceptance criterion, name the function each half of the test drives, so the refusal and the in-memory move are asserted on different entry points."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D1
    summary: loom's move table also maps the bare scalar loom.discussion to discussion.model (internal/loomengine/movedkeys.go:12); D1 drops only the flat discussion_* names, and D2 moves loom.discussion whole, so an old scalar discussion value lands as a scalar where motif's template holds a mapping and fails the shape check
    fix: "In D1, say loom's table drops the bare discussion entry as well as the flat discussion_* names. In D2, give motif an in-module move table holding discussion -> discussion.model, run after the cross-module pass, as D2 already says of jacquard's table for its flat names. Add a scalar loom discussion value to the walk test fixture in the first acceptance criterion, expecting motif.discussion.model after the walk."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D3
    summary: The walk's failure restore snapshots only the config dir and registered modules' local files (internal/hubreconcile/walk.go:583-608), so once tapestry is unregistered a walk that fails after the pass deletes tapestry.local.yaml and restores nothing, losing local values
    fix: "In D3, state that every file the cross-module pass removes or creates, worktree, local and hub base, joins the walk's snapshot and restore (snapshotConfig and restoreConfig in internal/hubreconcile/walk.go), so a failure after the pass leaves each old file as it was and removes each new one. Do the same for lym config reconcile's own restore path where it has one."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D3
    summary: "D3 and D5 name lym config reconcile --apply for the board dir, but with no --layer that command runs only ReconcileAll on the worktree (internal/configcli/configcli.go:590-596). It neither removes the hub stub nor moves a default-layer value, and today's default-layer warning already names lym config reconcile --layer default --apply from the prime (internal/configengine/config.go:342-343)."
    fix: "In D3, name lym config reconcile --layer default --apply from the hub's prime worktree as the one command that removes the hub stub, and state that the change makes that path (reconcileDefaultLayer in internal/configcli/hubwide.go) remove it. ReconcileHubWideAt today writes an emptied file as the header-only base and never deletes it. In D5, keep lym config reconcile --apply for the worktree and local layers and name the --layer default form for the default layer, in both the warning text and the Bound's list of reconciles. Update the Auto-mode assumptions bullet on the stub to match."
  - id: F7
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md#Open risks
    summary: "Ordering against config-version-skew (T7) is a parent call. While this task lands first, an older running build fails its profiles load and every run seed once the walk moves profiles.yaml and run_settings, since checkProfiles is the profiles module's CheckLoad (internal/configreg/configreg.go:174) and PrepareRunSettings refuses an unregistered module (internal/configreg/runsettings.go:55-57)."
    fix: "For the run's parent: choose one. (a) Land config-version-skew first, so a build that tolerates unknown modules in settings blocks is deployed before this task's walk moves them. (b) Land this task first and accept that every older build still running fails its profiles load and run seeds until it is replaced, as the Constraints bullet states. (c) Widen this task to keep old-named blocks readable by older builds, which the support log's Rejected alternatives turned down. Record the call as a decision on this run."
  - id: F8
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D2
    summary: The walk commits only the files Result.ChangedFilesRel names for registered modules (internal/hubreconcile/walk.go:267-276, 394-404; internal/configsync/configsync.go:97-106), so the worktree tapestry.yaml removal and the hub stub rewrite reach no commit list unless the pass reports them
    fix: "In D2, state that the cross-module pass reports each old-module file it rewrites or removes, and its moved lines, in the reconcile's results. The walk's hub commit, each worktree's reconcile commit and the moved-keys notice then carry them."
  - id: F9
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D3
    summary: "This hub's _bolt loom.yaml holds only the discussion block, and MoveKeys returns zero bytes when the root empties (internal/yamlengine/move.go:121-122). D3 covers emptied files only for tapestry, so the hub loom.yaml becomes a zero-byte base rather than the header-only base, and an emptied loom.local.yaml or worktree loom.yaml is left in place."
    fix: In D3, state that a loom file the pass empties becomes the header-only base (configengine.SparseBaseHeader) when it is the hub base file, and is removed when it is a worktree or local file. Make the hub loom.yaml in the first acceptance criterion's fixture hold only a discussion block, as this hub's does, and assert the header-only result.
  - id: F10
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md#D7
    summary: "D7 names only the overview line, Config reinterpretation and Keys the template lacks. pattern/PATTERN-config-layers.md's Layers rule (line 7, the module's move table) and its Local files rule (the only removals are Seed-Child's rewrite and a local file pruned to nothing) would then contradict D2's cross-module move and D3's removal of an emptied tapestry.local.yaml."
    fix: In D7, add the Layers rule and the Local files section to the background rules the change rewrites. The Layers rule says a reconcile moves a key any module's move table names, across modules too. The Local files rule lists the removal of a local file a move emptied. Extend the PATTERN acceptance Review bullet to name both.
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md#Acceptance criteria
    summary: "Two acceptance criteria leave their tier to the reviewer: the configengine case only says it sits beside the walk test, and the loom recipe tests bullet names none"
    fix: In the configengine bullet, name the tier and say it is a row of configengine's existing load test, not a test of its own. In the loom recipe tests bullet, name the tier of the tests it means. Unverified which tier those loom recipe tests run at; read them before naming it.
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#Constraints
    summary: The first Constraints bullet says the move runs only in configsync and hubreconcile's walk, while D4 adds an in-memory move in configreg's settings-block reads
    fix: "Reword the bullet: the file move runs only in configsync and hubreconcile's walk, and configreg's settings-block reads apply the same table in memory without writing (D4)."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D5
    summary: "D5's Bound says nothing but the listed reconciles moves a file-layer value. The single-pair reconcile (hubreconcile.Ensure with a pair, reaching reconcilePair at internal/hubreconcile/walk.go:196-208) also runs ReconcileAll."
    fix: In D5's Bound, add the single-pair reconcile to the list, or replace the list with every caller of configsync.ReconcileAll and ReconcileHubWideAt, since the pass runs at their head.
---

### [BLOCKING] The cross-module pass has no target file on clone and `lym fabric reconcile`, and the Constraint fixes the opposite order

**Location:** `_lym/discussion/decision-record.md` D2, D3 and the Constraints bullet on the new modules' hub base files.

**Issue:** D2 runs the pass before any module's turn. The `SeedDefaults` seed happens inside a module's own turn of `ReconcileHubWideAt` (`internal/configsync/configsync.go:515-530`), so even in the walk `jacquard.yaml` and `motif.yaml` are absent when the pass runs.
Clone (`internal/fabriccli/clone.go:73`) and `lym fabric reconcile` (`internal/fabriccli/fabric.go:705`) run without `SeedDefaults`, and the record does not say the pass creates the target.
D3 still rewrites the hub `tapestry.yaml` to a stub, so on a hub not yet walked, `plan.max_bounces: 2` has nowhere to go and can be lost, against the Goal's "no lost value".
The interactions, existing-paths, bound-breaker and walkthrough lenses each reported this; it is merged here.

### [MEDIUM] Whole-area move entries drop old leaves the new path never set

**Location:** `_lym/discussion/decision-record.md` D2.

**Issue:** `yamlengine.MoveKeys` judges "new path held" per table entry (`internal/yamlengine/move.go:93-99`).
With `loom.discussion` → `motif.discussion` as one entry, an older build's later `discussion.max_bounces` in `loom.yaml` is dropped whole once `motif.discussion` holds `reviewer_fan`, although `motif.discussion.max_bounces` was never set.
D2's "dropped when its new path is already set" and D5's "stays ignored until a reconcile moves it" both fail.

### [MEDIUM] D4's in-memory move and D5's write refusal share one function

**Location:** `_lym/discussion/decision-record.md` D4, D5 and the `configreg` acceptance criterion.

**Issue:** `validateRunSettings` (`internal/boardcli/runsettings.go:217-235`) calls `configreg.PrepareRunSettings` and stores what it returns.
If `PrepareRunSettings` moves old names, as D4 says, a `run_settings` write of `tapestry.implementer` is stored under `jacquard`, not refused as D5 says.
The record names no split between read and write callers. Interactions and bound-breaker both reported this.

### [MEDIUM] The bare scalar `loom.discussion` has no owner after D1

**Location:** `_lym/discussion/decision-record.md` D1, D2.

**Issue:** `loomMovedKeys` maps `"discussion"` to `discussionModelKey` (`internal/loomengine/movedkeys.go:12`, `internal/loomengine/keys.go:92`).
D1 drops only the flat `discussion_*` names, and D2's whole-area move carries a scalar `discussion: opus` into `motif.discussion`. The template holds a mapping there, so the load fails on shape.

### [MEDIUM] A failed walk loses `tapestry.local.yaml`

**Location:** `_lym/discussion/decision-record.md` D3.

**Issue:** `snapshotConfig` covers the config dir and the `LocalFile` path of each registered module only (`internal/hubreconcile/walk.go:583-608`), and local files live outside the config dir.
Once `tapestry` is unregistered, a failure after the pass restores nothing for its local file, and the local values are gone.

### [MEDIUM] D3 and D5 name the wrong reconcile command for the board dir

**Location:** `_lym/discussion/decision-record.md` D3, D5.

**Issue:** `runReconcile` with no `--layer` runs `ReconcileAll` on the worktree only (`internal/configcli/configcli.go:590-596`). Only `--layer default` reaches the board dir (`internal/configcli/hubwide.go:185-231`).
Today's default-layer warning names `lym config reconcile --layer default --apply` from the prime (`internal/configengine/config.go:342-343`).
So D3's stub remover and D5's default-layer warning and bound name a command that does neither.
Every lens reported it, and I confirmed it in the handler's own reading.

### [MEDIUM] Ordering against `config-version-skew` is the parent's call

**Location:** `_lym/discussion/decision-record.md` Open risks and the version-skew Constraints bullet.

**Issue:** The Open risk is a design conflict with another run, a question only the parent settles, not a fact deferred to Plan.
The cost of landing first is larger than "the profiles check" suggests: `checkProfiles` is the profiles module's `CheckLoad` (`internal/configreg/configreg.go:174`), so every strict load of profiles on an older build fails once the walk moves the blocks.
T7's board entry asks for older builds to tolerate newer config; only a T7 build deployed before this walk avoids the failure.

### [LOW] The pass's file changes reach no commit list

**Location:** `_lym/discussion/decision-record.md` D2.

**Issue:** The walk builds its commit lists from `Result.ChangedFilesRel()` of registered modules (`internal/hubreconcile/walk.go:267-276`, `394-404`), and `tapestry` is no longer registered.

### [LOW] Emptied `loom` files are left zero-byte or in place

**Location:** `_lym/discussion/decision-record.md` D3.

**Issue:** `_bolt/_lym/config/loom.yaml` holds only `discussion:`, and `MoveKeys` returns `[]byte{}` for an emptied root (`internal/yamlengine/move.go:121-122`). D3 says nothing of an emptied `loom` file.

### [LOW] D7 misses two background rules the design changes

**Location:** `_lym/discussion/decision-record.md` D7.

**Issue:** `pattern/PATTERN-config-layers.md` line 7, the Layers rule, ties moves to "the module's move table".
Its Local files section lists the only removals of a local file, and D3's removal of an emptied `tapestry.local.yaml` is neither.

### [LOW] Two acceptance criteria name no tier

**Location:** `_lym/discussion/decision-record.md` Acceptance criteria.

**Issue:** The `configengine` case says only "beside the walk test", and the loom recipe tests bullet names no tier, so the reviewer must infer both.

### [LOW] Constraint bullet 1 rules out D4's in-memory move

**Location:** `_lym/discussion/decision-record.md` Constraints.

**Issue:** "The move runs only in `configsync` and `hubreconcile`'s walk", while D4 applies the table in `configreg` reads.

### [LOW] D5's Bound misses the single-pair reconcile

**Location:** `_lym/discussion/decision-record.md` D5.

**Issue:** `Ensure` with a pair reaches `reconcilePair` (`internal/hubreconcile/walk.go:196-208`), which runs `ReconcileAll`, and so the pass. D5's Bound says nothing else triggers one.

## Rejected

- Unpinned facts in D2 and D3 ("modules reconcile in name order", "a header-only file is a present base", "an older build loads `tapestry` from template defaults"): each holds. Name order is `configreg.Modules`' sort (`internal/configreg/configreg.go:188`), and the header-only base is pinned by `pattern/PATTERN-config-layers.md`'s Strictness rule. These are facts about lym's own code, not about git or another tool, so the unpinned-tool-fact bullet does not apply.
- The `yamlengine.MoveKeys` semantics D2 states (null dropped, new path wins) match `internal/yamlengine/move.go:39,94-99`. The defect in how D2 applies them per area is F2.
- Hub-wide config writes, edits to this task's own board entry, and filing or promoting a task: none of the Decisions asks for one. The `profiles.yaml` and hub base moves happen in the walk at runtime, not as writes by the run.
- Support log against record: every lens finding the support log marks fixed carries its requirement in `decision-record.md`. What remains in the support log is deliberation.
- The new `PATTERN-config-layers` overview text is 280 characters, at the cap and not over it.

---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/hardencli/cli.go:293
    summary: "commitSandboxConfig still calls configengine.Set(fabricengine.ConfigDirs(prime), loom, LayerWorktree). A sandbox hub has a Bolt checkout and its prime is the main worktree, so Prime is now true, LayerFile refuses the worktree layer and Set fails with 'the worktree layer of the loom config does not apply here'. The lym harden sandbox setup breaks."
    fix: "In internal/hardencli/cli.go commitSandboxConfig, write the friction.model override into the Bolt checkout's loom.yaml, which is now the prime's tracked config, and commit it there instead of in the prime's records. Take the board dir from fabricengine.ConfigDirs(prime).Board. Run the write inside fabricengine.NewBolt(boardDir).PullThenCommitWritten with one fabricengine.BoltWrite whose Write calls configengine.Set(configengine.Dirs{Board: boardDir}, loomengine.ConfigSpec(), configengine.LayerDefault, pairs) and returns []string{configengine.ConfigFileRel(\"loom\")}, passing fabricengine.NewMutations(filepath.Dir(boardDir)) as walk.go:313 does. Drop the fabricengine.CommitAnchoredPaths call on the prime. Unverified: whether hardencli may import the Bolt write path under PATTERN-fabric-boundary; if it may not, route the write through the configcli hub write path that `lym config loom --layer default` uses. Add a row to the hardencli test that drives commitSandboxConfig if one exists; none was found in this review."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/config.go:313
    summary: "LoadConfig still skips the per-task check for any value whose origin is LayerDefault. That skip assumed the Bolt beam.yaml decides no task. The diff makes that file P0's own, so in the prime `lym config beam --set autonomy=maybe` (and an editor save) now writes and commits an invalid per-task value: validateHubFile and checkHubModule both load Dirs{Board}, where the check is skipped. Every task's lookup then refuses it hub-wide, and the deleted step that reported refused values in that file has no replacement."
    fix: "In internal/dobbyengine/config.go LoadConfig, remove the `if origin == configengine.LayerDefault { continue }` branch of the TaskSettingKeys loop, so a per-task value from the Bolt file is checked like any other. Its refusal's way forward uses beamSetCommand(false), `lym config beam`, which in the prime now writes the Bolt file. Add one row to the existing configcli TestDispatchLayers table: a set of autonomy=maybe with prime true and no layer is refused with exit code 1, and the board's beam.yaml keeps its seed. Unverified: a hub whose Bolt beam.yaml still holds a value the deleted step left there as refused will now fail beam loads until the operator sets that key. That is the intended way forward, since the per-task lookups already refuse the value."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/primefold.go:168
    summary: "When the prime's or the board's file does not parse, foldPrimeFile returns a plain fmt error. boardErrorFor renders a WorktreeError with no File, whose way forward is 're-run this command'. The hub-wide write fails the same way on every walk, so lym beam start, lym batten run and adopt check keep failing, and `lym config <module>` in the prime cannot reach the prime's file, since --layer worktree is refused there."
    fix: "In internal/hubreconcile/primefold.go foldPrimeFile, parse each side before the merge. For a board file that does not parse, return &configsync.FileError{Module: module.Name, Path: boardFile, Err: err}, so boardErrorFor gives the existing board way forward that names the file and `lym config <module> --layer default`. For a prime file that does not parse, do not fail the walk: in foldPrimeConfig, treat it as held. Leave it in place, set fold.deferred, and log a warning naming the file with the way forward 'fix or delete <file>; the next verb that loads a reconciled config folds it'. Cover both in one new row of the existing hubreconcile integration test TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto, a prime beam.yaml holding `autonomy: [`, asserting the walk returns no error and leaves the stamp stale."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/primefold.go:140
    summary: "renamePrimeBeamValues drops the held result of RenameWorktreeValues. A prime account number whose letter the committed list lacks, or any number while claude.yaml is uncommitted, folds into the Bolt beam.yaml as a number. addRenamedAccountLetters scans only worktree files, so the letter is never added and the number never renamed, and the walk still writes the stamp. The rewritten accountletters test moved this case from the prime to the pair, so nothing covers it."
    fix: "In internal/hubreconcile/primefold.go, return held from renamePrimeBeamValues. In foldPrimeConfig, when held is true, do not fold the prime's beam.yaml this walk: skip foldPrimeFile for it and set fold.deferred, so the stamp stays stale. addRenamedAccountLetters runs later in the same Write closure over the walk's worktrees, the prime included (accountrename.go:105 reads each worktree's anchor), so it then adds the letter. A later walk renames the number and folds the file. Update the comment above renamePrimeBeamValues, which says a held number folds as it is. Add the prime back to TestEnsure_RenamesLegacyAccountValuesToListedLetters as a fixture holding `account: 3`, asserting the first walk leaves it in the prime and the second folds `account: C` into the board's beam.yaml."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/walk.go:99
    summary: "Ensure skips the walk while the stamp names the running build and every Bolt repo default exists. A prime config file that comes back after this build stamped the hub is therefore never folded, and every load ignores it because the prime has no worktree layer. The file can come back as a commit from a machine on an older build, whose reconcile moves the per-task keys into the prime again. Its values silently decide nothing. The change description's claim that 'this build's next walk folds them again' does not hold."
    fix: "In internal/hubreconcile/walk.go, extend the stamp's staleness check beside repoDefaultAbsent so that a per-worktree module's file in the prime's anchor also makes the stamp stale. Locate the prime without git through dotgit.ListWorktrees(geom.WorktreePath)[0], as hubgeom.PrimeWithoutGit does, and stat configengine.ConfigFile(<prime anchor>, module.Name) for each non-hub-wide module. Unverified: how to resolve the prime's anchor from hubreconcile without importing hubgeom (lymcwd.ResolveWorktree is what PrimeWithoutGit uses), and whether that import is allowed. If neither is, replace the claim in _lym/landing/summary.md's Old builds bullet with one saying such a file waits for the next build's walk."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubforge/seed.go:34
    summary: "hubforge.SeedConfig still writes and commits config into the prime's weft, a layer the prime no longer loads. Its callers in orchcli's smoke tests (smoke_cycle_test.go:202, smoke_live_test.go:90) and loomcli (smoke_helpers_test.go, integration_parkedresume_test.go) seed config the prime is expected to run on, which now loads only after a walk folds it. Meanwhile the diff adds two per-package duplicates, webstercli's seedBoltConfig and reedcli's seedBoltReedConfig, outside the shared kit."
    fix: "Add a shared helper to internal/hubforge/seed.go, SeedBoltConfig(tb, h, configByModule), that writes each module's file under h.BoardDir() as configengine.ConfigFile(h.BoardDir(), module). Replace webstercli's seedBoltConfig and reedcli's seedBoltReedConfig with it. Move every SeedConfig caller whose test reads the seeded value in the prime to it: the orchcli smoke tests and the loomcli smoke and parked-resume tests. Keep SeedConfig only for a caller that seeds the prime's weft on purpose, as fabriccli's addreconcile test does to drive the fold, and reword its doc to say the prime loads that file only once a walk folds it into the Bolt checkout. Unverified per caller: whether each one reads the value in the prime. Read each before moving it."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubreconcile/hubreconcile.go:112
    summary: "A reconcile failure on a prime worktree file, a held file the prime's worktree step reaches, still names \"lym config <module>\" on it as the way forward. In the prime that command now writes the Bolt file, and --layer worktree is refused, so it never touches the failing file."
    fix: "In internal/hubreconcile/hubreconcile.go WorktreeError.Error, for a non-board error whose File lies in the prime's anchor, name only 'fix <file> or delete it, then re-run this command'. Carry that through a new bool field on WorktreeError, set where reconcileWorktree wraps the prime's failure, since walkHub knows the prime. Unverified: the exact site where reconcileWorktree builds the prime's WorktreeError; read it before adding the field."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/heddleengine/render.go:99
    summary: "Dirs builders outside fabricengine.ConfigDirs never set Prime: heddleengine/render.go:99 and :389, fabriccli/clone.go:106 and configsync.go:231. In the prime they still stack a prime worktree file the fold held back, so heddle's derived layer and WiredNames read a value every ConfigDirs load ignores. This is one method gap, not one per site."
    fix: "Build these Dirs from fabricengine.ConfigDirs, or carry its Prime value into them. heddleengine's render request takes an Anchor and a BoltDir; add a Prime field, set it at the request's construction from fabricengine.ConfigDirs(location).Prime, and pass it at render.go:99 and :389. In fabriccli/clone.go:106, pass fabricengine.ConfigDirs(l) in place of the hand-built Dirs. Leave configsync.ReconcileAll as it is, since reconciling a held prime file there is wanted. Unverified: where heddleengine's render request is built and whether that site holds a location; read it before choosing the field."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/reinterpret.go:103
    summary: "The ReinterpretPullRequestMergeIn doc says 'a merge-in in the hub file is reported by the hub reconcile's check of the per-task values that file holds'. The diff deletes that check (HubDefaultSettings, moveBeamDefaultsToPrime)."
    fix: "In internal/dobbyengine/reinterpret.go, replace that sentence with one saying that a merge-in in the hub file is refused by the beam load's per-task check, which F2's fix makes cover the hub file. If F2 is fixed another way, name the check that reports it."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/primefold.go:200
    summary: "When the prime's removal commit lands but Fabric.Commit still returns an error, commitPrimeFold returns that error. The walk then logs 'removed but not committed' and leaves the stamp stale, though the removal is committed."
    fix: "In internal/hubreconcile/primefold.go commitPrimeFold, when res.Committed() is true and err is non-nil, log a warning naming the commit as landed and the error, with the way forward the commit's error names, and return nil. Return an error only when nothing was committed."
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:31
    summary: "The change description's first design decision opens 'The decision names the prime's weft config as a whole', naming the run's recorded decision, which the rubric's names-of-the-tooling rule bars from the change description."
    fix: "In _lym/landing/summary.md, replace that bullet's sentence with: 'The prime's whole weft config moves into the Bolt checkout, not beam.yaml alone.'"
---

The diff makes the change the amended board entry asks for: Bolt is P0, the prime has no worktree layer, the per-task chain's P0 place reads the Bolt files, `DefaultDenied` and the beam move are gone, and the walk folds the prime's files with the prime winning, then commits the prime's removal after the Bolt commit.
Two places the diff leaves behind break that change: a production writer of the prime's worktree layer, and the beam load's skip of per-task values in the Bolt file.

### [BLOCKING] The harden sandbox writes a worktree layer the prime no longer has

**Location:** internal/hardencli/cli.go:293

**Issue:** `commitSandboxConfig` sets `friction.model` through `configengine.Set(fabricengine.ConfigDirs(prime), …, LayerWorktree, …)`.
`CloneAndWireFromLocalOrigin` clones a single-repo hub, which has a Bolt checkout, and its prime is the main worktree, so `ConfigDirs` now sets `Prime`.
`LayerFile` (layers.go:197) then gives no worktree file, and `layerPath` (set.go:29) returns "the worktree layer of the loom config does not apply here".
No hardencli test drives it, so the verify gate cannot catch it.

### [BLOCKING] Per-task values in the Bolt beam.yaml go unchecked on write and load

**Location:** internal/dobbyengine/config.go:313

**Issue:** The `LayerDefault` skip in `LoadConfig`'s per-task loop rested on the Bolt file deciding no task, which the diff reverses.
In the prime, `lym config beam --set autonomy=maybe` now goes to `setHubWide`.
There, `validateHubFile` checks only the template's types, and `checkModuleWrite` runs `LoadConfig` with `Dirs{Board}`, whose per-task values all originate in `LayerDefault`.
Before this change, the same command wrote the prime's worktree file, whose origin is checked, so it was refused.
The value is now committed to P0's file, and every task's lookup refuses it at read time (`fileTaskSetting`).

### [MEDIUM] A fold that cannot parse a file has no way forward

**Location:** internal/hubreconcile/primefold.go:168

**Issue:** `yamlengine.Merge` fails on a file that does not parse, and the plain error reaches `boardErrorFor` with no `configsync.FileError`, so `WorktreeError.Error` (hubreconcile.go:106) says "re-run this command".
`Ensure`'s callers, `beamcli`, `adoptcli` and `battencli`'s wire, fail on every walk until someone finds and fixes the file by hand.

### [MEDIUM] A held prime account number folds as a number and is never renamed

**Location:** internal/hubreconcile/primefold.go:140

**Issue:** `RenameWorktreeValues` reports `held`, and `renamePrimeBeamValues` discards it.
The number reaches the Bolt `beam.yaml`, which neither `RenamedAccountLetters` nor the per-worktree rename ever reads.

### [MEDIUM] A prime file that returns after the stamp is never folded

**Location:** internal/hubreconcile/walk.go:99

**Issue:** The stamp check stats only the Bolt repo defaults (`repoDefaultAbsent`).
A prime file restored by an older build's commit stays in the prime, ignored by every load, until the next binary changes the stamp.

### [MEDIUM] Test fixtures still seed the prime's weft config

**Location:** internal/hubforge/seed.go:34

**Issue:** `SeedConfig` writes `configengine.ConfigFile(h.WeftBase, module)` and commits it in the prime's records, a layer the prime no longer stacks.
The diff moved some callers onto two new local helpers rather than the shared kit, against PATTERN-test-isolation's one `internal/testkit/<kit>/` or `hubforge` for shared support.

### [LOW] The worktree error's way forward names a command that skips the prime's file

**Location:** internal/hubreconcile/hubreconcile.go:112

**Issue:** For the prime, `lym config <module>` now addresses the Bolt file, so the alternative the message offers cannot fix a held prime file.

### [LOW] Dirs built outside ConfigDirs carry no Prime

**Location:** internal/heddleengine/render.go:99

**Issue:** Focus directive 2: no builder writes the prime's file, but a held prime file still feeds heddle's derived layer and clone's `WiredNames`.
`dobbyengine.RenameWorktreeValues` (reinterpret.go:428) writes the worktree layer only for a file already present, which the fold then takes.
`configsync.ReconcileAll` reads it and adds no new prime file.

### [LOW] Stale comment names the deleted per-task check

**Location:** internal/dobbyengine/reinterpret.go:103

**Issue:** The sentence points at the deleted `HubDefaultSettings` step.

### [LOW] A landed fold commit is logged as not committed

**Location:** internal/hubreconcile/primefold.go:200

**Issue:** `commitPrimeFold` returns the post-commit error, and `reconcileHubWide` (walk.go:330) logs "removed but not committed" and leaves the stamp stale.

### [LOW] The change description names the run's decision

**Location:** _lym/landing/summary.md:31

**Issue:** "The decision names the prime's weft config as a whole" refers to the run's recorded decision, not to the repository's own subject.

## Rejected

- Prime detection through `GitDir == CommonDir` (focus 1): pairs are linked worktrees made with `AddWorktree`, so only the code repo's main worktree reads as the prime. That agrees with `findPrime`'s and `PrimeWithoutGit`'s first-listed worktree, and a separate-git-dir clone still reads as main. Not a defect.
- Fold precedence (focus 3): `yamlengine.Merge(lower=board, upper=prime)` takes upper's unit at every key, carries open maps and whole entries whole, and replaces lists as one unit. That is the stack's own rule, so the prime wins as the ruling says.
- Fold rollback and ordering (focus 4): the Write closure runs once. `snapshotPrimeConfig` runs before the fold, a failed or skipped board write restores `primeBefore` and `prior`, and `commitPrimeFold` runs only after `PullThenCommitWritten` returns without error. `ReconcileHubWideAt`'s seed from the prime's anchor sees the folded files as absent, which is right.
- Uncommitted path mapping (focus 5): `filepath.Join(Rel(prime.Path, prime.Anchor), ConfigFileRel)` matches the slash-converted records paths, the same form the deleted beam step used, and the go-git status lists untracked files one by one.
- `DefaultDenied` removal and non-prime places (focus 7): the per-task lookup reads only each place's own files, `Dirs{Anchor}` for beams and tasks, so no non-prime place reads the Bolt per-task keys except through the chain's P0 place. A `LoadConfig` of a task stacks the Bolt file under the task's own, but the per-task values are read through the lookup.
- configcli in the prime (focus 8): set and edit both take `LayerDefault` through `refuseHubWrite` and `setHubWide`/`editHubWide`, and the `--layer worktree` refusal names `--layer default`, no layer, or `--layer local`.
- code-scope lens: no findings, and every change traces to the Goal or the parent's added entry.

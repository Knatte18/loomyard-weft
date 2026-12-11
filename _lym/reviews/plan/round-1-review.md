---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:affected-set
    location: _lym/plan/05-bolt-squash-verb.md:20
    summary: "Cards 5 and 8 add fixture builder calls (`hubforge.NewOneRepoHub`, `hubforge.CloneSecond`, `hubforge.SeedFabricConfig`) to internal/fabricengine's tests, which already hold exactly 64 calls against `builderCallCap = 64`. `TestEngineTests_StayWithinTheBuilderCallCap` (tier0) then fails at card 5's own card gate, and no card lists the cap (PATTERN-fabric-core, Tests)."
    fix: "In 05-bolt-squash-verb.md add `internal/fabricengine_test#builderCallCap` under **Edit:**. Add an Intent sentence: the cap in internal/fabricengine/builderbudget_test.go rises by exactly the builder calls `TestBoltSquash_FoldsOriginAndRealignsBothClones` adds, because the decision record's acceptance criteria require that two-layout flow test, and the const's comment names it. In 08-squash-switch-wiring.md replace the Uses entry `internal/hubforge#SeedFabricConfig` with `internal/configengine#ConfigFile` and `internal/fabriclayout#BoltDir`. Rewrite the test paragraph so `TestLoadConfig_ReadsTheBoltSquashSwitch` writes `bolt_squash: true` with os.WriteFile to `configengine.ConfigFile(fabriclayout.BoltDir(h.Path), \"fabric\")`, the path hubforge.SeedFabricConfig writes (internal/hubforge/seed.go:95-103), and builds its hub with the package's own `newBroadHub`, so card 8 adds no builder call. Both target changes passed `lym loom validate-plan --overlay`. Unverified: that LoadConfig reads the uncommitted file. SeedFabricConfig also commits it, and the commit is the only difference."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/05-bolt-squash-verb.md:50
    summary: "Card 5 writes `Bolt.Squash` as imperative engine code that decides the verb's outcomes itself. That breaks PATTERN-fabric-core (rules only in fabriccore, snapshot to action list, one runner per action kind). The engine decides the skip-switch outcome, push error or pull skip to failed, the step-2 divergence abort, no group to nothing, the check error to failed, and lease versus other refusal. Only the fold plan and the check sit in fabriccore, and no core rule or tier0 row covers those decisions, unlike `Bolt.Pull`, which runs `fabriccore.BoltPullRule` through `runRule` (internal/fabricengine/bolt.go:264-290, internal/fabriccore/boltpull.go:84)."
    fix: "In 02-squash-fold-rule.md add under **Create:** `plan:internal/fabriccore#BoltSquashRule` -> `func BoltSquashRule(snapshot Snapshot) Answer` and `plan:internal/fabriccore_test#TestBoltSquashRule` -> `func TestBoltSquashRule(t *testing.T)`. The rule reads a snapshot of the squash facts (sync options, the owed-push and pull outcomes, local tip, upstream tip, read chain, now, and the import, check and leased-push outcomes). It answers each phase with a refusal or an action list: push owed, pull, import chain, check, leased push, pull. It decides every outcome above, and its tier0 table has one row per outcome. In 05-bolt-squash-verb.md add `plan:internal/fabriccore#BoltSquashRule` under **Uses:**. Rewrite the Intent so `Bolt.Squash` reads the snapshot through `snapshotReader` fields and runs the rule through `runRule`, with one runner per new action kind (import chain, leased push) in internal/fabricengine/runners.go's `runnerRegistry`, and maps errors to the core's outcome classes in the engine alone. Both target changes passed `lym loom validate-plan --overlay`. The new action-kind constants and runner names are the fixer's to choose. Their exact symbols were not overlaid."
  - id: F3
    severity: BLOCKING
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/05-bolt-squash-verb.md:20
    summary: "`BoltSquashResult` breaks the mutation-record invariant. The verb force-pushes origin's board ref and realigns, so it is a mutating verb. PATTERN-fabric-core (`The executor records in fabricengine.Mutations what each effect did`) and internal/fabricengine/doc.go:75-84 require its result type to embed `MutationRecord` and copy the recorder's snapshot on every return. The card's result carries only `Losses`, records no entry for the leased push (`fabriclayout.KindRemoteBranchUpdated` exists, internal/fabriclayout/mutation.go:36), and adds no row to `destructiveGuardMutatingResultTypes` (cmd/lym/destructiveguard_test.go:157-177), so the guard stays silent."
    fix: "In 05-bolt-squash-verb.md add `cmd/lym#destructiveGuardMutatingResultTypes` under **Edit:** with the row `{\"BoltSquashResult\", \"internal/fabricengine/boltsquash.go\"}`. Rewrite the Intent so that `BoltSquashResult` embeds `MutationRecord` as its first field and the verb copies `rec.Snapshot()` into it on every return. The leased push appends `fabriclayout.KindRemoteBranchUpdated` naming the board ref and the new tip right after it lands. `Losses` stays, taken from the same recorder. The ImpactSummary names the new table row. The target change passed `lym loom validate-plan --overlay`."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/09-pattern-docs-note.md:4
    summary: "`pattern/PATTERN-fabric-core.md`'s `Execution stays in the engine` section says a destructive action runs only through internal/fabricengine/destroy.go. Card 5's leased force-push in boltsquash.go, which the declared PATTERN-fabric-boundary text allows, falsifies it, and card 9 updates only the fabric-boundary files."
    fix: "In 09-pattern-docs-note.md add `pattern/PATTERN-fabric-core.md` under **Edit:**. Add an Intent sentence: its `Execution stays in the engine` bullet on destroy.go names the one exception, the board branch's leased history push in internal/fabricengine/boltsquash.go, as the declared PATTERN-fabric-boundary text states it. The target change passed `lym loom validate-plan --overlay`."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/09-pattern-docs-note.md:41
    summary: "Card 9 files D9's note with labels `enhancement` and `fabric`, but `lym board upsert --help` says a note needs exactly one label (`a task needs a type label, a note exactly one`), so the board refuses the note and D9 goes uncarried."
    fix: "In 09-pattern-docs-note.md change the board note's labels to the one label `enhancement`, and keep kind `note`, slug and body as written."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/09-pattern-docs-note.md:31
    summary: "Card 9 adds the reflog expiry to PATTERN-fabric-boundary's `### Store housekeeping` section. Two of its lines stay false: the opening sentence listing what only housekeeping.go does omits reflog expiry, and the bullet saying housekeeping `deletes reflog entries only past git's own default expiry` contradicts card 4's immediate expiry of unreachable entries."
    fix: "In 09-pattern-docs-note.md extend the `### Store housekeeping` sentence so it also rewrites the section's opening sentence to name the reflog expiry after a realign. It also rewrites the no-destructive-primitive bullet to say housekeeping drops at once the reflog entries no tip reaches after a realign, and otherwise only those past git's default expiry."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/06-squash-event-kind.md:6
    summary: "The doc comment of `hubevents.Important` (internal/hubevents/importance.go) lists the kinds outside both importance lists, which the actor rules judge. `KindBoltSquash` joins that set by card 6's design, but card 6 does not edit the comment, so it goes stale."
    fix: "In 06-squash-event-kind.md add an **Edit:** group with `internal/hubevents#Important` before **Uses:**. Add an Intent sentence: its doc comment names a board squash attempt among the kinds the actor rules judge. Add `**ImpactSummary:** One new constant and one doc sentence of Important; no caller or importance verdict changes.` before **Commit:**. The change passed `lym loom validate-plan --overlay`."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/05-bolt-squash-verb.md:55
    summary: "With `opts.SkipGit` or `opts.SkipPush` set, card 5 returns `BoltSquashNothing`. Card 7 then closes the day and records a `nothing to fold` event, although the verb read no chain. That writes a false line into the event record that D8 makes the one durable trace of the squash."
    fix: "In 05-bolt-squash-verb.md return `BoltSquashFailed` for the skip switches, with an error naming the switch that held the squash and that nothing was read or pushed. That keeps the day open and the event line true. Card 7 needs no change."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/02-squash-fold-rule.md:54
    summary: "Card 2's baseline refusal (a `Last` dated before its predecessor) says its error `names the way forward card 5 words`. That refers forward to a later card, and fabriccore, a leaf package, cannot render the key through configengine. Card 5's way forward (turn the switch off and file a bug note) also misdescribes this case. It is clock skew in real data, and it clears once the cutoff moves past that commit."
    fix: "In 02-squash-fold-rule.md say the baseline refusal's error names only the mismatch (the baseline's day and its `Last`'s day). In 05-bolt-squash-verb.md give that mismatch its own way forward, matched on a sentinel card 2 declares: nothing was pushed, and a later day's attempt folds past the skewed commit, so no action is needed unless it repeats."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/08-squash-switch-wiring.md:48
    summary: "`TestLoadConfig_ReadsTheBoltSquashSwitch` is tier1, but card 8 names no file for it. A test file holds one tier (cmd/lym/tiertags_test.go), and fabricengine has tier0 test files beside tier1 ones."
    fix: "In 08-squash-switch-wiring.md name the test's file as internal/fabricengine/broadsquash_test.go, card 5's new tier1 file, which card 8 already runs after."
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/00-overview.md:41
    summary: "The overview's Shared Decision and card 9 say the fabric vocabulary rule the old PATTERN-fabric-boundary line carried stays in its fabric vocabulary section. The old line's dropped clauses are the fabric membership, import and knows-nothing rules, which pattern/PATTERN-fabric-boundary.md holds under `## Fabric isolation`. The vocabulary section is about naming fabric, warp and weft."
    fix: "Correct only the wording in 09-pattern-docs-note.md, and in the overview Shared Decision when the frame allows it. The rule the old line carried stays in the background's `## Fabric isolation` section, enforced by `TestFabricProduction_ImportsNothingAboveFabric` and `TestFabricTests_ImportNothingAboveFabric`."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/07-dobby-daily-squash.md:44
    summary: "Card 7 places D4's no-prime-owner bound on a nil `Deps.Owner`, and adds a nil-`Enabled` branch. Production wires `Owner` for every dobby (internal/beamcli/dobbydeps.go:492-508), and card 8 sets `Enabled` together with `Squash`, so neither nil branch is reachable. The bound in fact holds because `boardengine.OwnedElsewhere` reads an empty owner as not elsewhere."
    fix: "In 07-dobby-daily-squash.md drop the nil-`Owner` and nil-`Enabled` branches. State that a hub with no prime owner lets every machine try because the wired `Owner` returns an empty owner, which `boardengine.OwnedElsewhere` reads as not elsewhere. A nil `BoltSquash.Squash` still runs no job."
  - id: F13
    severity: NIT
    class: design
    origin: lens:guard-reach
    location: _lym/plan/04-realign-reflog-expiry.md:26
    summary: "`expireRealignedReflogs` plans an expire-nothing branch for a detached HEAD. `realignBolt` runs only with a base from `judgeBoltRealign`, which reads nothing on a detached HEAD (internal/fabricengine/boltrealign.go:69-80), so the state cannot occur there."
    fix: "In 04-realign-reflog-expiry.md drop the detached-HEAD branch, and read the branch through `Repo.HeadRef` as an invariant the realign already established."
  - id: F14
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/plan/01-chain-committer-identity.md:31
    summary: "`TestFirstParentReads` compares only commit m1 (internal/gitrepo/firstparentreads_integration_test.go:109-118). Card 1 makes `one of its commits` with `commitApart`, so a read that copies the author into the committer fields fails only if that commit is m1."
    fix: "In 01-chain-committer-identity.md say m1 is the commit made with `commitApart`."
  - id: F15
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/plan/03-history-rewrite-writes.md:44
    summary: "Card 3 edits `gitrepo/doc.go`'s write-side list, but the doc holds no such list. Its CLI section names reads, and its writes sit in scattered sentences."
    fix: "In 03-history-rewrite-writes.md name the doc's `# Two backends` paragraph on what runs the git CLI as the place that gains the fast-import chain writer and the reflog expiry."
---

### [BLOCKING] Cards 5 and 8 break the fabricengine builder-call cap

**Location:** `_lym/plan/05-bolt-squash-verb.md:20`
**Issue:** The fabricengine test files hold exactly 64 builder call sites today, and `builderCallCap` is 64 (`internal/fabricengine/builderbudget_test.go:16`).
Card 5 adds `hubforge.NewOneRepoHub` and `hubforge.CloneSecond`, and card 8 adds `hubforge.SeedFabricConfig`, so the tier0 cap test fails at card 5's own card gate.
Two lenses and the handler counted the calls independently.

### [BLOCKING] The squash verb decides its outcomes in the engine, contrary to PATTERN-fabric-core

**Location:** `_lym/plan/05-bolt-squash-verb.md:50`
**Issue:** `Bolt.Squash` runs D5's steps as imperative code and decides each outcome itself: the skip switches, step-1 failures, the divergence abort, nothing to fold, check failure, and lease versus other refusal.
PATTERN-fabric-core puts a verb's rules in `fabriccore` as a snapshot-to-action-list rule, tested at tier0, with the engine running one runner per action kind.
The existing Bolt verbs follow it (`Bolt.Pull` runs `fabriccore.BoltPullRule` through `runRule`).
The decision record licenses no departure: its Constraints place the rule in `fabriccore` under that same entry.

### [BLOCKING] `BoltSquashResult` skips the mutation record

**Location:** `_lym/plan/05-bolt-squash-verb.md:20`
**Issue:** The verb force-pushes and realigns, yet its result type neither embeds `MutationRecord` nor records the leased push.
Card 5 also adds no row to the guard's table of mutating result types, so the guard cannot catch the gap.
This breaks PATTERN-fabric-core's execution rule and the fabricengine package doc's mutation-record section.

### [MEDIUM] PATTERN-fabric-core's background still says destructive actions run only in destroy.go

**Location:** `_lym/plan/09-pattern-docs-note.md:4`
**Issue:** Card 5 adds a leased force-push in `boltsquash.go`, which the declared fabric-boundary text allows.
Card 9 leaves `pattern/PATTERN-fabric-core.md`'s execution section, which still names `destroy.go` as the only home of a destructive action.

### [MEDIUM] D9's board note carries two labels and is refused

**Location:** `_lym/plan/09-pattern-docs-note.md:41`
**Issue:** `lym board upsert --help` requires a note to carry exactly one label, and card 9 gives it `enhancement` and `fabric`.

### [LOW] Store housekeeping lines left false by the new expiry

**Location:** `_lym/plan/09-pattern-docs-note.md:31`
**Issue:** Two lines of the section stay false: its opening sentence and the bullet on reflog entries expiring only past git's default.

### [LOW] `Important`'s doc comment goes stale with the new kind

**Location:** `_lym/plan/06-squash-event-kind.md:6`
**Issue:** The comment enumerates the kinds the actor rules judge, and card 6 adds one without editing it.

### [LOW] Skip switches report a false nothing-to-fold

**Location:** `_lym/plan/05-bolt-squash-verb.md:55`
**Issue:** A held squash reports `nothing to fold`, which closes the day and writes a false event line.

### [LOW] Baseline refusal's way forward is borrowed from a later card and misfits the case

**Location:** `_lym/plan/02-squash-fold-rule.md:54`
**Issue:** The refusal's error wording is deferred to card 5's switch-off-and-file-a-bug text.
The case it covers is clock skew in real data, not a bug, and it clears once the cutoff moves past the skewed commit.

### [LOW] The switch test names no file in a package with tier0 and tier1 files

**Location:** `_lym/plan/08-squash-switch-wiring.md:48`
**Issue:** Placed in a tier0 file, the test would break the one-tier-per-file rule.

### [LOW] Wrong background section cited for the dropped overview clauses

**Location:** `_lym/plan/00-overview.md:41`
**Issue:** The clauses the old overview line carried live in `## Fabric isolation`, not in the fabric vocabulary section.

### [LOW] Nil-seam branches carry D4's bound through unreachable code

**Location:** `_lym/plan/07-dobby-daily-squash.md:44`
**Issue:** Production never leaves `Owner` or `Enabled` nil.
The no-prime-owner bound holds through `OwnedElsewhere`'s reading of an empty owner, which the card does not name.

### [NIT] Detached-HEAD branch in the expiry cannot occur

**Location:** `_lym/plan/04-realign-reflog-expiry.md:26`
**Issue:** A detached HEAD never reaches `realignBolt`.

### [NIT] commitApart must make the compared commit

**Location:** `_lym/plan/01-chain-committer-identity.md:31`
**Issue:** The test asserts only m1, so the committer check bites only when m1 is the commit `commitApart` made.

### [NIT] gitrepo doc has no write-side list

**Location:** `_lym/plan/03-history-rewrite-writes.md:44`
**Issue:** The card names a list the doc does not hold.

The handler checked the rest and found no defect:

- **Fidelity:** every Decision (D1 to D5, D7 to D9, the post-Discussion entry) and every Constraint is carried, and so are both declared PATTERN changes.
- **Config and board entry:** the default-off `fabric.bolt_squash` ships in code, no card writes a hub config, and no card edits the task's board entry.
- **Order:** the `After` lists match every cross-card use.
- **Tier0 budget:** card 2 states under 0.1 s and card 7 about 0.3 s, and no other card adds a tier0 test.
- **Edit groups:** they list member glyphs, no signature change lacks an arrow, and every ImpactSummary states a conclusion.
- **Narrowing:** no card deletes, empties or narrows a test.
- **Card claims checked in code:**
  - `Deps.Owner` and `PauseCovers` are wired as card 7 says.
  - The pause gate guards each network call (`pushInRound`, `withRemoteRefs`).
  - Card 4's three realign callers (`runners.go:445`, `originreconcilemoves.go:295`, `pushclassified.go:1055`) all go through `realignBolt`.
  - The `ChainCommit` struct conversion holds.
  - `loop.go`, at 986 lines, stays under the cap.
  - The `dobbydeps.go` ratchet holds.
- **Card 5's aborts:** the divergence abort, check abort and lease refusal each have a named input that reaches them through the afterPull, beforeImport and beforePush hooks, in both layouts.

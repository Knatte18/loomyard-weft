## Batch 01-autonomy-level-names, attempt 1

- Card 5 deletes On; it now lives on stopclass.Level and every .On() caller reaches it through the alias.
- The off pointer line stays exactly " Autonomy is off.".
- renamedAutonomyBooleans is not yet in renamedValues(); card 2 registers it.
- Not listed by card 1 but changed: internal/loomcli/notifystamp_integration_test.go (the fix commit), and line 230 of
  four recordings under internal/testkit/tmuxrec/testdata, which held the old bar word (edited by the card gate's fixer).
- Listed by card 1 but left unchanged, naming no level value: the doc.go of orchengine, orchcli, reedengine and arbiterstop.
- contracts/orchrole/orch-role.md:36 still says an `autonomy:` value other than `false`; card 1 does not target it.
- The card gate runs tier0 only. Tier1 was also run over the packages with edited integration tests; the one failure it
  found is fixed, and loomcli and arbiterstop passed tier1 on the fixed tree. Tier2 and higher were not run.

Reads:
- `internal/stopclass/stopclass.go`: Level, its three constants, Levels, On, ReadStampedLevel and Settle
- `internal/dobbyengine/config.go`: AutonomyLevel alias, its constants, LoadConfig and checkTaskSetting with the beam.autonomy refusal
- `internal/dobbyengine/reinterpret.go`: renamedValues, renamedAutonomyLevels and renamedAutonomyBooleans
- `internal/dobbyengine/state.go`: ReadState, which normalises the stamped tick level
- `internal/arbiterstop/budget.go` lines 20-59: RuleBudget, which compares with AutonomyHalts
- `internal/hubgeom/autonomy.go`: Autonomy, the live read of a worktree's level
- `internal/orchengine/prompt.go` lines 55-75: autonomyLines and WithLaunchFacts

## Batch 02-autonomy-level-migration, attempt 1

Card 2 is committed and its card gate passed; tier1 of internal/hubreconcile passed too (41 tests).
The card gate's cold fixer also edited internal/configreg/configreg_test.go (the registration-order lists now hold the two new IDs) and rewrapped comments.
TestEnsure_StaleWalk no longer holds an `unattended` fixture: the walk moves a hub file's per-task autonomy into the prime's own beam.yaml,
so the hub base file cannot be asserted after a walk; the test reads the moved `halts` in the prime's beam.yaml instead, and the prime gains two commits (the move, then its reconcile).
The board's board.json and rendered files stay dirty after a walk that carries run_settings, so that test judges the board by assertConfigDirClean.
Later cards that touch the hub's fixture hub: its board tracks the two new markers, which the test removes with git rm to make them pending.

Reads:
- `internal/dobbyengine/reinterpret.go`: renamedValues, renamedAutonomyBooleans, renamedText, carryAutonomyRenames, ReinterpretAutonomyLevels and the profile reinterpretation
- `internal/hubreconcile/reinterpret.go`: carryAutonomyFull and carryAutonomyLevels, the once-per-machine carries behind carriedMarker
- `internal/hubreconcile/ensure_integration_test.go` lines 424-640: TestEnsure_StaleWalk, the one walk over a stale hub with every kind of change

## Batch 03-settlement-action-table, attempt 1

Card 3 is committed and its card gate passed (tier0 card and guard).
The action rows live in the new internal/stopclass/actions.go; Verdict and its three new constants stay in stopclass.go.
actionRow keeps one verdict field per level (off, halts, full) and Decide switches on the level, so a caller never indexes by level order.
A row's text holds %s placeholders for its keys in key order; the rows that name a setting (discussion, raddle-proposal, drift-judge)
carry the key both in keys and in settingKey, and their text ends "; %s decides at the level off".
No accessor returns a row's text or keys yet: card 7's RenderActions needs one added to actions.go.
The cold fixer rewrapped two comments in actions.go.

Reads:
- `internal/stopclass/stopclass.go`: Class, Level, Levels, ReadStampedLevel, Verdict and Settle with the stop class table
- `internal/stopclass/export_test.go`: TableClasses and now TableActions, the test-only views of the tables
- `internal/stopclass/actions.go`: Action and SettingKey constants, actionRow, actionOrder, actionTable, Actions and Decide

## Batch 04-run-sites-ask-table, attempt 1

Card 4 is committed; the card gate passed (tier0 card and guard), and tier1 passed for TestWireProduction_OrchAutonomousReadsFullAsOn, TestPawlDeps_AutonomousReadsFullAsOn and TestRunAutonomy_ForcesTheRunsKeysOverARealHub.
autonomySettingLookup moved out of internal/loomcli/wiring.go into the new internal/loomcli/autonomy.go, so wiring.go shrank to 1706 lines and its fileLengthRatchet entry is 1706.
sheddriver/drive.go and loomengine/config.go keep their line counts, so their entries are unchanged.
Beyond the card's names, circling.go gained the helper acceptHeld(deps) (held, reading), and goDriver gained acceptHeld() beside goDriver.autonomy() in stopidentity.go, so drive.go does not grow.
goDriver.level() reads off for an unread level, as the card says. The cold fixer changed it to halts to make an operator settle in my new test row; I reverted that.
The unread-level row in TestGoDriver_HandBackClassOfAStop therefore expects class operator-step with settle orch, because Settle gives the operator only at halts and full.
Settle itself still sees off for an unread level: a later card must not assume the driver's unread level reaches the operator.
The refusal ways forward circlingWayFull and circlingWayFinalizeFull now take the slug and the key by index (%[1]s, %[2]s) and name `lym tender pause <slug> --hold` and an "[operator] held" line.

signature change: internal/loomcli#circlingDeps.autonomy: a field returning the level, whether it read, and the read's refusal -> func() (level stopclass.Level, refusal error, read bool) (the order follows hubgeom.AutonomyWithRefusal, so the field is wired by returning its call.)

Reads:
- `internal/loomcli/circling.go`: circlingDeps, circlingVerb, finalizeCirclingVerb, fullAutonomyAcceptHold, preRun wiring and the way-forward constants
- `internal/sheddriver/stopidentity.go` lines 225-310: goDriver.autonomy, level, acceptHeld and recordHalt, which calls Settle
- `internal/loomcli/autonomy.go`: autonomySettingLookup, which asks the loom raddle, motif Discussion and drift judge rows

## Batch 05-dobby-sites-ask-table, attempt 1

Card 5 is committed; its card gate passed at tier0 (card and guard). Tier1 was not run.
Level.On and boardengine.AutonomyFullText are deleted, with no caller left.
dobbyengine/severe.go gained the helper lymActs(action, level), which asks Decide at a read level and tests for VerdictLym; severeHalts, chaseStall and intakeStep use it.
boardView.intakeText checks the root value against stopclass.Levels() before Decide, since Decide panics on a non-level.
TestRenderToDisk_ShowsTheIntakeRow now has UnderHalts and UnderNoLevel rows beside UnderFull.
TestSevereHalts_StallChase needed no edit: its halts row was already in place since card 1.
The cold fixer fixed gofmt in dobbyengine/doc.go and split over-long comment lines in boardengine/doc.go and severe.go.

Reads:
- `internal/dobbyengine/severe.go` lines 237-300, 562-622, 730-778: severeHalts, chaseStall and warnSlackReach, the three branches that compared levels
- `internal/dobbyengine/intake.go` lines 61-105: intakeStep with its two full-level branches
- `internal/boardengine/beammodes.go` lines 340-362: boardView.intakeText with the intake row's mode

## Batch 06-triage-cadence-keys, attempt 1

Card 6 is committed; its card gate passed (tier0 card and guard). Tier1 TestBeamModes* in internal/hubgeom passed too.
The new checks and LookupTriage live in the new internal/dobbyengine/triagesetting.go (TriageSetting, LookupTriage, parseTriageTypes, wholeNumber, triageTakes, checkTriageValue); checkTaskSetting in config.go asks triageTakes for the three non-cadence keys and takes the cadence through its allowed-values switch.
beam.triage_types is refused when it names no label, but a trailing comma is accepted ("bug, enhancement," reads as two types), because the card's TestLookupTriage needs that; the card's "each non-empty once trimmed" is read as "at least one non-empty label".
dobbyengine names no aliases for the four keys: ConfigSpec and the check use beamsetting's names directly, and hubgeom's BoardSettingKeys imports beamsetting.
The settings view puts Triage cadence and Triage types right after Autonomy, in BeamMode.settings and settingLabels.
internal/landingshed/finalize.go keeps exactly 1819 lines (unnamedBeamKeys got its four keys on the same line), so its ratchet entry is unchanged.
internal/landingshed/doc.go holds no text on the config-change notice's unnamed keys, so it was not edited.
The card's "template rows and an entry's run_settings overriding the cadence live in TestLoadConfig alone" was not possible there (no entry in that test); those rows are in a TestLookupTaskSettings subtest.
Filter syntax for one tier1 test: lym gate test --tier 1 ./internal/hubgeom -- -run 'TestBeamModes'.

Reads:
- `internal/dobbyengine/config.go` lines 155-200 and 303-395: ConfigSpec's category map, LoadConfig's per-task check loop, and checkTaskSetting with its per-key branches
- `internal/dobbyengine/tasksetting.go` lines 263-325: lookupTaskSetting and lookupWithPlace, which check each place's value through checkTaskSetting
- `internal/hubgeom/beammodes.go` lines 34-48 and 119-185: BoardSettingKeys, readTaskSettings with its unread fallback, and readBeamSettings
- `internal/boardengine/beammodes.go` lines 38-70 and 172-210: BeamMode, its settings method, the setting labels and settingLabels

## Batch 07-role-renders-table, attempt 1

Card 7 is committed and its card gate passed (tier0 card and guard); tier1 was not run.
stopclass.RenderActions lives in internal/stopclass/actions.go and returns the table with no trailing newline; it panics on a missing key name.
The new orchengine/autonomytable.go holds autonomyTableKeys, AutonomyTable and autonomyTableMarker; prompt.go gained the autonomyRoleFile constant.
The overview's `### Autonomy` subsection sits at the end of the Modules section, before "Execution stack", and holds the rendered block between the markers; the cold fixer filled the block.
role-autonomy.md dropped the `## Full autonomy` and `### Triage of bug notes` sections.
It also dropped the bug-note age sentences of the release section, which named Triage of bug notes and beam.triage_wait_h: card 8 owns the triage text and must put its own back.
The release section now makes a motif task from a note that needs a Discussion (motif-from-note row) and leaves a project or profile `wide` to the operator.
Glossary lines changed: autonomy, halts (new), full autonomy, settlement table; the triage cadence line was not added, as card 7 does not list it.
Fixer rewrapped comments in contracts/orchrole/orchrole.go, orchengine/doc.go and autonomytable_test.go.

Reads:
- `internal/stopclass/actions.go`: Action and SettingKey constants, actionRow, actionOrder, actionTable, Actions, Decide and now RenderActions
- `internal/orchengine/prompt.go` lines 90-120: RenderRoleFile, which fills role-autonomy.md's marker
- `internal/orchengine/autonomytable.go`: autonomyTableKeys and AutonomyTable
- `docs/overview.md` lines 2130-2180: the Autonomy subsection and the rendered table block between the markers

## Batch 08-beam-triage, attempt 1

Card 8 is committed; its card gate passed at tier0 (card and guard). Tier1 TestHubIntakeDeps_ReadsTheBoard and TestHubDobbyDeps_* in internal/beamcli passed.
Triage lives wholly in internal/dobbyengine/triage.go: TriageDeps, NoteView (covered), TriageState (Since replaces Stamp, FullSince, FullLeft),
TriageTick (Covered and Read replace BugNotes), advanceTriage, recordedTick, triageLineGoes, triageStep, runTriage, recordTriageTick (moved from intake.go), postTriage and triageLine.
intakeStep now returns only an error and sets LineOwed on every conclusion and on a listing that started no agent; the intake row decides whether a listing runs.
daemon.tick ends with one deferred d.runTriage(ctx, now); loop.go is at 991 lines.
postTriage sends a level's line only when that level holds a fresh or due note; a line lists every covered note of its level outside the held set.
Beyond the card's names: beamcli gained dobbytriage.go (hubTriageDeps, triageNotes) and autonomyReader in dobbyintake.go, which both hubIntakeDeps and hubTriageDeps take.
bugNotes is gone; dobbydeps.go stays at 1596 lines (its header pointer line was dropped for the Triage field), so its ratchet entry is unchanged.
Tests: startPrimeOrch was split out of orchMailHub in dobbynoticestamp_integration_test.go.
OrchLive is false for the fake prime orch in tier1, so TestHubIntakeDeps_ReadsTheBoard asserts the negative only: a beam's Post fails and the prime's orch receives no mail.
A board write refuses a beam project, so that test writes the beam entry into board.json first; a beam's notes inherit the prime's level.
role-triage.md (new, embedded as orchrole's triage, listed in OnDemand) holds the moved triage how-to; role-autonomy.md's Releasing notes takes a covered note past the orch's own beam.triage_wait_h.
TestIntakeStep_HoldsWhatFullCannotVouchFor is deleted; its cases live in TestTriageStep_ListsCoveredNotesByCadenceAndLevel's subtests.

Reads:
- `internal/dobbyengine/triage.go`: TriageDeps, NoteView, TriageState and TriageTick, advanceTriage, triageLineGoes, triageStep, runTriage, postTriage and triageLine
- `internal/dobbyengine/intake.go` lines 60-95: intakeStep, which concludes the agent, lists at the intake row's level and owes the triage a line
- `internal/dobbyengine/loop.go` lines 880-895: daemon.tick's intake block and the one deferred runTriage call
- `internal/beamcli/dobbytriage.go`: hubTriageDeps and triageNotes
- `internal/dobbyengine/intake_test.go`: intakeHarness with its triage seams, and TestTriageStep_ListsCoveredNotesByCadenceAndLevel

## Batch 09-autonomy-table-pattern, attempt 1

Card 9 is committed and its card gate passed (tier0 card and guard); the scan found no level comparison outside internal/stopclass on the first run.
The scan lives in internal/stopclass/levelscan_enforcement_test.go: levelComparisons returns the three forms (constant, literal, list), and a Detector subtest holds the snippet table.
The scan matches an operand by its last name, in parentheses or under a one-argument conversion; a switch with no tag is skipped, since its cases are compared by the BinaryExpr walk.
The cold fixer shortened the doc comment of isLevelListSearch to one line.

Reads:
- `internal/configreg/keynames_enforcement_test.go`: the scankit.Walk enforcement test pattern with RequireFloor, followed here
- `internal/testkit/scankit/scankit.go` lines 20-200: Options, File.AST and FileSet, and Walk, which skips testdata and records directories
- `pattern/PATTERN-run-fsm.md`: the layout of a PATTERN background file, with Rule lines and a Held by line

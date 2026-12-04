```yaml
lens: coverage
outcome: reported
```

Coverage lens: every decision and acceptance criterion mapped to its card and planned test, with the gaps below.

**Findings**

1. **MEDIUM**, Review criterion on docs naming the four triage keys. No card makes `README.md`, `docs/overview.md` or `contracts/orchrole/orch-role.md` name beam.triage_cadence, beam.triage_types, beam.triage_batch_min and beam.triage_batch_count.
   - Card 7 has `README.md` name only the levels.
   - Card 8 has `docs/overview.md` say lines go "on its beam's cadence", and orch-role.md only adds the role-triage.md pointer.
   - Only `internal/dobbyengine/template.yaml` (card 6) names the keys.
   - Evidence: `07-role-renders-table.md` README and overview bullets, `08-beam-triage.md` "Role text and docs".

2. **MEDIUM**, D3/D4 unread level on the driver site. Card 4 has `internal/sheddriver#goDriver.facts` call `Decide(ActionAcceptHeld, d.level(), true)`.
   - `d.level()` comes from `hubgeom.Autonomy`, whose failed read answers `off` (`internal/hubgeom/autonomy.go:107-110`).
   - So an unread level reaches the accept-held row as `off`, never the row's unread column `full`.
   - D3 says each row reads its most restrictive column when the level does not read, `full` for this row.
   - The site passes a near operand: a fallback level marked "read" where the record names the unread column.
   - No planned test reaches the driver at an unread level, or at `halts` against `full`.

3. **BLOCKING (if a zero-valued root reading reaches it)**, D4 board intake row.
   - Card 5 has `internal/boardengine#boardView.intakeText` call `Decide(ActionIntake, stopclass.Level(root.Value), true)`.
   - The switch guards only `root.Unread` (`internal/boardengine/beammodes.go:355-359`). A root reading that is neither unread nor a valid level, such as the zero `BeamMode` of a view rendered with no installed modes, now panics, since card 3 has `Decide` panic on a level outside the constants.
   - Today that case falls to the manual row.
   - No card states the input the row can hold, or guards a non-level value. `TestRenderToDisk_ShowsTheAccounts` may render with no modes installed.

4. **MEDIUM**, D7/D8 intake-owed line. Card 8 has `daemon.intakeStep` set `LineOwed` on a conclusion only "where the intake row reads `lym`", which is `full` alone.
   - D8 lists "an intake conclusion owes a line and a fresh note stands" with no level condition.
   - D7 says the prime's conclusion with a fresh covered note owes a line at once.
   - Below `full` covered notes are now listed, so a conclusion at `halts` or `off` (the agent is concluded at every level) owes no line under the plan.
   - The operand is the timer-listing row, not the line rule. No planned row of `TestTriageStep_ListsCoveredNotesByCadenceAndLevel` covers an owed line.

5. **MEDIUM**, the Review criterion on the change description. `00-overview.md` Shared Decisions defers it to "Finalize's, not a card", and nothing in the plan carries the statement to the describer.
   - The criterion is that below `full` a hub now receives triage lines asking for proposals, and that cadence `off` stops them.
   - The plan argues it holds with no carrier.

6. **LOW**, D2's walk criterion. In card 2's `TestEnsure_StaleWalk` each place holds only one of `true` or `false`: hub `true`, worktree `false`, local `true`, run_settings `false`, profile `true`.
   - The criterion has every place hold `true` and `false`.
   - So the hub-file and profile rewrite of `false`, and the run_settings and worktree rewrite of `true`, go unexercised at the walk tier.

7. **LOW**, D8's upgrade case. Card 8's broad test claims "one filed before the upgrade's first tick [is] held", but names no seeding of a pre-change state record. That record would hold the old `stamp`, `full_since` and `bug_notes` keys.
   - Without such a seed the row only re-tests the first-triage hold. The tolerant read of old keys, and the move of the stamp to `since`, go unpinned.

8. **LOW**, D3's closed row set. `TestDecide_ActionRows` checks `Actions()`, which returns `actionOrder`, against its own list.
   - A row added to `actionTable` and missing from `actionOrder` escapes both the test and `RenderActions`.
   - "A test fails on an action row without a verdict at every level" holds only for rows in `actionOrder`.

9. **LOW**, fidelity on D6's covered note. Card 8's `NoteView.covered` adds "no park", stated in Shared Decisions.
   - D6 defines a covered note exhaustively, as open, no Sketch, no `outsider_text`, a type label in triage_types and cadence not `off`, and names no park.
   - The extra exclusion is scope the record does not license.

10. **LOW**, D2's alias reader caller. After card 8 nothing reads `TriageTick.Level`, so `ReadState`'s normalisation is the only production caller of `stopclass.ReadStampedLevel` and serves a field nobody reads.
    - D9's per-level lines use each note's own level.
    - No planned test pins `ReadState` reading a stamped `true` as `halts`.

**Mapping**

| Decision or criterion | Card | Test |
|---|---|---|
| D1 levels, toggle, bar words and labels | 1 | `TestAutonomyToggle_StepsOffOnFullAndPrintsEachLevel`, `TestStepAutonomy_WritesTheLevelOfTheBeamItRunsIn`, `TestStatusFormatActions_TogglesFollowTheFollowButton` |
| D1 board settings view shows `halts` | 1 | `TestBeamModes` |
| D1 orch launch lines | 1 | `TestWithLaunchFacts` |
| D2 refusal of old values | 1 | `TestAutonomyLevels_EveryCheckingPathTakesTheThreeLevels` |
| D2 alias reader | 1 | `TestReadStampedLevel` |
| D2 migration | 2 | `TestEnsure_StaleWalk` plus the dobbyengine rows (see findings 6 and 10) |
| D3 action rows and cells | 3 | `TestDecide_ActionRows` |
| D4 circling and finalize accept, budget accept | 4 | `TestCirclingVerb_*`, `TestRuleBudget` |
| D4 ApplyAutonomy | 4 | `TestApplyAutonomy`, `TestAutonomySettingLookup` |
| D4 dobby chase | 5 | `TestSevereHalts_StallChase` |
| D4 driver | 4 | none (finding 2) |
| D4 Bouncer | 4 | unchanged existing tests |
| D5 role file and overview block | 7 | `TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt`, `TestOverviewAutonomyTable_MatchesTheRenderer` |
| D6 keys and settings view | 6 | `TestLookupTriage`, `TestLookupTaskSettings`, `TestLoadConfig`, `TestBeamModes` |
| D7 to D9 | 8 | `TestTriageStep_ListsCoveredNotesByCadenceAndLevel`; `TestHubIntakeDeps_ReadsTheBoard` for "no other orch receives it" |
| D10 | 7 and 8 | review only |

Every other Review criterion is carried by card 7 or 8, except findings 1 and 5.

Calls made:
- I read `configengine.RefusalOfNewerBuild`, `reedengine/bar_test.go`'s test names and `boardengine/beammodes.go:350-366`, because my context lacked the build-skew logic, the test pinning the toggle label and the intake row's switch guards.

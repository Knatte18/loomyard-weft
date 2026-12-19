---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/06-root-gated-flow.md
    summary: Card 6's attach steps cannot reach the branches they name. The run Wait just finished has had its run dir removed by finalize's Done cleanup, and a dead strand is removed only when strandRemovable holds.
    fix: "In card 6's Intent, replace the attach half. Attach to a finished run over a run record seeded with seedAttachRun (attach_test.go, same package), whose outcome reads running and whose output files all exist, so dispositionCandidate answers verdictAttachable and AttachGated harvests it. Assert found true and the recorded outcome. Do not attach to the run the flow's own Wait finalized, whose run dir finalize removes (wait.go, the os.RemoveAll in finalize's Done cleanup). For the respawn row, seed a record whose strand reed tracks and strandRemovable (stop.go:296) accepts: live with a terminal outcome, or own-window and present with a dead pane. Assert found false and one fakeReed.RemoveStrandCalls entry for that strand. Unverified: that seedAttachRun's options can set every field these two rows need."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/00-overview.md
    summary: The Aggregate goal (D1) bullet names the cutting cards but gives no cut card a line budget, which the rubric's aggregate-goal rule requires.
    fix: "In 00-overview.md's Aggregate goal bullet, give each cut card its bar against the before table. Card 9: the root package ends below 32701 test lines and below 277 top-level tests, so it deletes at least eight tests to offset the seven that cards 2 to 8 add, plus the lines cards 1 to 8 add. Card 14: claudeengine ends below 18657 lines and 213 tests. Cards 11 to 13 already leave it nine tests fewer, and card 13 deletes three files of 309 lines and the eight tests in hookcmd_integration_test.go lines 117 to 812. Card 20: codexengine ends below 4808 lines and 63 tests. Cards 16 to 19 already leave it three tests fewer, and card 19 deletes two files of 384 lines. Name the candidates the plan already rests on for card 9: the tests card 3 names (TestPollEventsTick_OutstandingBackgroundWork, TestPollEventsTick_GatedWaitingWithOutputFilesIsNotAnArrival, TestRun_Wait_HeldTurnEnd) and the gate tests of gate_terminal_test.go and gate_list_test.go that card 2 names. Restate on cards 9, 14 and 20 the bar each one carries."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/11-claude-slice-rule.md
    summary: Card 11 leaves three TestBatchingNudge rows with no home. ReadFromTheFirstLineAloneIsSilent and WholeReadOfAShortFileIsSilent are decided by input.sliced(), and LastLineWithoutANewlineCounts by shuttleengine.CountLinesUpTo. None is a count or modification-time row of sliceBreach, and the card neither keeps nor moves them.
    fix: "In card 11's Intent, add ReadFromTheFirstLineAloneIsSilent and WholeReadOfAShortFileIsSilent to the TestBatchingNudge rows that stay, beside the two sliced() rows already named. They reach sliced()'s negative arms (batchingnudge.go:226-231), which no sliceFacts row can build. Name LastLineWithoutANewlineCounts as dropped: it re-checks a lower package's answer, which TestCountLinesUpTo in internal/shuttleengine/filetail_test.go pins (its doc comment says an unterminated last line counts). Unverified: that the kept rows still fail when sliced() breaks."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/09-root-cut.md
    summary: The redundancy runs depart from the parent's latest recorded command. Cards 9, 14 and 20 write -out .scratch/redundancy-<pkg>-before.md and -after.md, not .scratch/test-redundancy-test-cut-shuttle.md, and none names the stderr line 'redundancy - <pkg> (<n> tests)' as evidence.
    fix: "In card 9 steps 1 and 5, card 14 steps 1 and 5, card 20 steps 1 and 5 and the overview's Deletion by report bullet, write every run with -out .scratch/test-redundancy-test-cut-shuttle.md, as the parent's entry 'The redundancy report runs per task with tier tags into its own scratch file' gives. Have each step record the stderr line, in the parent's form with a colon after redundancy, and the report's candidate list in the change description before the next run overwrites the file."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/14-claude-cut.md
    summary: "Card 14's D8 update covers only what card 10 moved or card 14 removed. Row 97 of docs/research/no-fake-other-modules/shuttle-reed.md cites envfile_integration_test.go, which card 13 deletes, so no card updates it."
    fix: "In card 14 step 6, widen the update to the claudeengine rows naming a test or file card 10 moved, card 13 removed or this card removed. Name the shuttle-reed.md:97 citation of envfile_integration_test.go, which now reads hookcmd_integration_test.go alone."
---

### [MEDIUM] Card 6's attach steps cannot reach their branches

**Location:** `_lym/plan/06-root-gated-flow.md`

**Issue:** The card first drives the gated run to `OutcomeDone` with `Run.Wait`, then calls `Runner.AttachGated` "on the finished run" and expects the recorded outcome back.
`finalize` on `OutcomeDone` removes the strand and runs `os.RemoveAll(run.runDir)`, so the attach scan finds no candidate and answers not found.
A record that survived would still read terminal, and with its strand tracked and live `dispositionCandidate` (`attach.go`) answers `verdictRespawnEligible`, not attachable.
A finished run is harvested only when its record still reads running and every output file exists.
The respawn step expects `RemoveStrandCalls` to record the dead strand's removal.
But `removeSupersededStrands` removes only a strand that `strandRemovable` (`stop.go:296`) accepts: live, held, or own-window and present.
A plain dead pane is skipped.
D5 asks for both attach cases, so the flow must seed states that reach them.

### [MEDIUM] The aggregate goal has no per-card line budget

**Location:** `_lym/plan/00-overview.md`

**Issue:** D1 sets an aggregate goal: fewer test lines and top-level tests per cut package.
The rubric's aggregate-goal rule asks `## Shared Decisions` to name the cutting cards, each one's line budget and the kept tests.
The bullet names cards 9, 14 and 20 and counts the tests the earlier cards add or delete, but it states no line budget.
The goal is reachable: card 13 alone removes 309 lines in three files and eight tests spanning most of `hookcmd_integration_test.go`, and card 19 removes 384 lines.
The root package has no planned deletion outside card 9's report run, so its bar has to be stated.

### [MEDIUM] Card 11 leaves three TestBatchingNudge rows with no home

**Location:** `_lym/plan/11-claude-slice-rule.md`

**Issue:** The card keeps the two `sliced()` rows that fire, the switch row and the order row, and moves "the count and modification-time rows" into `TestSliceReason`.
`ReadFromTheFirstLineAloneIsSilent` (offset 1) and `WholeReadOfAShortFileIsSilent` are decided by `batchingHookInput.sliced()` returning false.
That happens before `judgeBatching` calls `sliceBreach`, so no `sliceFacts` row can build them, and the card neither keeps nor moves them.
`LastLineWithoutANewlineCounts` is decided inside `shuttleengine.CountLinesUpTo`.
A fact row takes the count as given and cannot hold that rule, so the card should name the row as a lower-package recheck that it drops.
Focus entry 6 asks exactly which rows the moved rule alone decides.

### [LOW] The redundancy runs depart from the parent's latest recorded command

**Location:** `_lym/plan/09-root-cut.md`

**Issue:** The parent's last entry gives every run's `-out` as `.scratch/test-redundancy-<task slug>.md`.
It also names the stderr line `redundancy: <pkg> (<n> tests)` and the candidate list as the evidence.
Cards 9, 14 and 20 write six differently named files and name no stderr line.
Their tags and `-pkg` form match the entry.

### [LOW] Card 14 misses the inventory row that cites a file card 13 deletes

**Location:** `_lym/plan/14-claude-cut.md`

**Issue:** `docs/research/no-fake-other-modules/shuttle-reed.md:97` cites `envfile_integration_test.go` for the `#!/bin/sh` stub `lym`.
Card 13 deletes that file, card 14 step 6 covers only what card 10 moved or card 14 removed, and card 20 step 6 covers only `codexengine` rows.
D8 needs the row to follow the cut.

## Rejected

- guard-reach finding 1 (card 3's "waiting turn end recorded" fact can never be false): the card adds no guard. It moves the existing `run.waitingTurnEnd == nil` check at `wait.go:1287` unchanged, and D2's review criterion says a move only extracts the decision with no change of behaviour. Dropping the check is a behaviour-neutral simplification no rule requires, and its table rows cost under 0.1 seconds.

## Focus departures

None. Each focus entry was driven:

- The aggregate goal (F2).
- The rule moves of cards 2, 3, 4, 11, 16 and 17. They hold against `wait.go`, `accountrelaunch.go`, both `batchingnudge.go` and `sandbox.go`: the counted returns stay at their sites, and the ratchet steps match `cmd/lym/filelength_test.go:52`.
- Card 1's type list. It matches every engine, reed and pane type outside the rig files. The only root files with a build constraint or an external package, `tenterreach_test.go` and `config_test.go`, declare none of them.
- The flows of cards 5 to 8 (F1). Cards 5, 7 and 8 reach their branches.
- Cards 13 and 19 against the deleted files. Every test, helper and build constraint is placed.
- The TestBatchingNudge rows (F3).
- The kept lists and the redundancy command (F4, F5). The kept lists match D6 and every test the `pattern/` backgrounds name.

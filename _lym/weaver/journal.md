## Batch 01-cells-key-name, attempt 1

Both cards were small and passed their gates on the first run.
The first gate run's cold fixer split two over-long comment lines (beamsetting.go and actions.go); keep comment lines under 120 characters.

Reads:
- `internal/stopclass/actions.go` lines 198-240: actionOrder and the start of actionTable, where a row is added.
- `internal/stopclass/stopclass_test.go` lines 120-160: TestDecide_ActionRows, the table of every row's verdicts.
- `docs/overview.md` lines 2519-2580: The autonomy-table block between the lym:autonomy-table markers.

## Batch 03-bouncer-hooks-split, attempt 1

The first gate run's cold fixer added `atHardCap` to the wanted states of every Bouncer test row whose round sits at the hard cap,
and wrote a round-1 review file in `TestBouncer_HardCapAwaitsOperator`, since `requireEscalationState` now reads `ReadEscalationFacts`, which needs a latest round.
`bouncer.go` and `wiring.go` ended exactly at their `fileLengthRatchet` entries (2412 and 1663), so no entry changed.
`wiring.go` holds one local `verdictFailingClosed` closure that both Bouncer hooks call, to stay at its entry.
Keep comment lines under 120 characters.

Reads:
- `internal/shedadapters/bouncer.go` lines 1705-1800: escalateRecording, atHardCap use, and awaitsOperator, where the hooks and the new at-hard-cap mark are read.
- `internal/shedadapters/escalation.go`: escalationHeader, escalationState and writeEscalation.
- `internal/shedadapters/escalationfacts.go` lines 14-130: EscalationFacts and ReadEscalationFacts.
- `internal/arbiterstop/extraround.go`: ExtraRoundOpen and AwaitsOperator.
- `internal/loomcli/wiring.go` lines 928-950: the shedrecipe.Env literal where the two Bouncer hooks are set.

## Batch 04-decide-takes-a-reading, attempt 1

Decide now takes stopclass.Reading; every caller passes Reading{Level, Read} built from what it held, so no verdict changed.
actions.go was rewritten whole because each row's unread literal changed from a Level to a Verdict.
The first gate run's cold fixer split two over-long comment lines in stopclass_test.go; keep comment lines under 120 characters.
Card 5 removes the slack-operator-only row and its two internal/slackcli Decide sites; card 8 hands the resolved reading to the accept-held callers and the autonomy module's rowOf callers.
internal/loomcli/wiring.go stays at 1663 lines, its ratchet entry.

Reads:
- `internal/stopclass/actions.go` lines 182-214: actionRow, actionOrder and the start of actionTable, where a row's unread verdict and noOverride are set
- `internal/stopclass/actions.go` lines 468-489: Decide, the one reader of a row's verdict
- `internal/stopclass/cells.go`: Cell, ParseCell, Override, RefusedOverride, UnreadPlace, Reading and AllowedOverrides
- `internal/stopclass/stopclass_test.go` lines 120-260: TestDecide_ActionRows, the table of every row's verdicts, allowed override sets and unread verdict
- `internal/loomcli/wiring.go` lines 928-950: the verdictFailingClosed closure and the shedrecipe.Env literal where the two Bouncer hooks are set

## Batch 05-drop-slack-operator-only, attempt 1

Card 5 passed its gate on the first run, with no fixer.
The row, the hook's pending-answer read, the relay's refusal and the turn-end file are gone; replyHook posts every reply as at off.
creelengine's reply mark (PostTags.TurnReply) stays as the record of a hook reply.
eventRead in internal/creelengine stays, since RecordsRead was its only reader but the journal still writes it.
Keep comment lines under 120 characters.

Reads:
- `internal/slackcli/hook.go`: replyHook, endTurn and answerPending, the hook's reads of the autonomy and the pending answer
- `internal/slackengine/outbound.go` lines 179-270: postMessages and its orchPostRefused and noticeRefusedPost branch
- `internal/slackcli/wiring.go` lines 124-174: wireProduction, where orchAutonomous was filled; runRelay at 492-542 set Hub.OrchAutonomous

## Batch 06-autonomy-cells-config, attempt 1

Card 6 passed its gate once the cold fixer added "autonomy_cells" to wantLocalDenied["beam"] in configreg_test.go and split four long comment lines.
CheckAutonomyCells walks every file layer of the stack, not only the resolved map, so a refused entry in any layer blocks a write.
configcli's resultRefusal runs Module.CheckResult after newLoadFailure in setChecked and writeHubWide.
internal/landingshed/finalize.go stays at its ratchet entry, 1669 lines.
Keep comment lines under 120 characters.

Reads:
- `internal/configcli/configcli.go` lines 381-420: setChecked, checkModuleWrite and newLoadFailure, where the result check is added
- `internal/configcli/hubwide.go` lines 445-477: writeHubWide, where the result check runs before the rollback
- `internal/landingshed/finalize.go` lines 897-960: configChangeNotice and its unnamedBeamKeys skip
- `internal/configcli/configcli_integration_test.go` lines 160-216: TestConfigOverRealHub's guardRows and their loop
- `internal/dobbyengine/autonomycells.go`: ConfigPerNameMaps, checkAutonomyCell and CheckAutonomyCells

## Batch 07-autonomy-cells-resolver, attempt 1

Card 7 adds LookupAutonomyCells and AutonomyCells in internal/dobbyengine/autonomycells.go, with no production caller until card 8.
TaskSettingChain gains AbsentParents, which parentOfChain fills and only LookupAutonomyCells reads.
The lookup reads a beam place's tracked file, the prime's Bolt file (hubFile set), and never an entry place, a local file or run_settings.
A refused entry's WayForward is checkAutonomyCell's whole error text, so it names the allowed verdicts and the write that lands in its own file.
Card 12 adds refuseTaskStrandCellWrite in internal/configcli/hubwide.go, called in dispatch before setModule on --set and --unset.
The tier1 row that allows a beam orch's worktree-layer write needs FABRIC_SKIP_PUSH=1, which the cold fixer set in the test's worktree-layer branch.
Keep comment lines under 120 characters and one sentence per line; the cold fixer re-broke comments in autonomycells.go and hubwide.go.

Reads:
- `internal/dobbyengine/tasksetting.go`: TaskSettingChain, TaskSettingPlace, isBeamMergeTask and the per-task lookups
- `internal/dobbyengine/autonomycells.go`: ConfigPerNameMaps, checkAutonomyCell and CheckAutonomyCells, now with AutonomyCells and LookupAutonomyCells
- `internal/hubgeom/tasksetting.go` lines 86-110: parentOfChain, the ParentOf walk that now records AbsentParents
- `internal/dobbyengine/tasksetting_test.go` lines 334-370: placeSpec and buildChain, with the new board field
- `internal/configcli/configcli.go` lines 535-575: dispatch, where the --set and --unset paths call the cell write guard
- `internal/configcli/hubwide.go` lines 60-100: hubWriteRefusal and refuseHubWrite, beside which refuseTaskStrandCellWrite sits
- `internal/configcli/configcli_integration_test.go` lines 160-240: TestConfigOverRealHub's guardRows and their loop, with the worktree-layer rows

## Batch 08-readers-carry-the-reading, attempt 1

Card 8 passed its gate on the first run, with a cold fixer that only split over-long comments (arbiterstop/doc.go, hubgeom/autonomy.go and its test, loomcli/circling.go); keep comment lines under 120 characters and one sentence per line.
hubgeom.AutonomyWithRefusal returns (stopclass.Reading, refusal); an unread level reads off with Read false and no overrides.
cellFailures warns once per worktree episode for a refused override or an unread place, and recovers on a clean reading.
runAutonomyStamps.reading (internal/beamcli/dobbyevents.go) is the one read that readLevel and the autonomy module and heldRoundReading share; readLevelInTick keeps its own board-based read.
sheddriver.Deps.Autonomy, autonomyengine.Deps.Level, circlingDeps.autonomy and arbiterstop.RoundHeld all carry the whole reading now.
Ratchet: internal/beamcli/dobbydeps.go lowered to 1305; sheddriver/drive.go (1148) and loomcli/wiring.go (1663) are unchanged.

Reads:
- `internal/hubgeom/autonomy.go`: the level readers and autonomyWithRefusal, now returning the reading
- `internal/beamcli/dobbydeps.go` lines 139-195: runAutonomyStamps with readLevel, readLevelInTick and tellRefusal
- `internal/beamcli/dobbyautonomy.go` lines 40-142: dobbyAutonomy's Level seam and heldRoundReading
- `internal/loomcli/circling.go` lines 95-140: acceptHeld and circlingDeps.autonomy
- `internal/sheddriver/stopidentity.go` lines 247-268: goDriver.autonomy, level and acceptHeld

## Batch 09-cells-move, attempt 1

Card 9 moved accept-held, scope-note and queue-move to operator, orch, orch, and set reports on resume, design-question and accept-held.
RowReports sits in internal/stopclass/export_test.go.
autonomyKeyName in internal/shedadapters/bouncer.go is replaced by autonomyCellsKeyName at the same lines, so bouncer.go stays at its ratchet entry, 2412.
The card gate does not run TestFileLength; the cold fixer's comment split had pushed bouncer.go to 2413, and a fix before the commit brought it back to 2412.
Count a changed ratchet file with wc -l before committing.
The cold fixer renamed a local `reading` to `orchMail` in internal/autonomyengine/held_test.go, where the new `reading` closure collides with the store read.
The held paths stay pinned through an accept-held@full override in the tests of sheddriver, arbiterstop, autonomyengine and loomcli.
Keep comment lines under 120 characters and one sentence per line.

Reads:
- `internal/stopclass/actions.go` lines 204-300: actionOrder and the start of actionTable, where each row's verdicts and reports flag are set
- `internal/stopclass/stopclass_test.go` lines 121-270: TestDecide_ActionRows, the table of every row's verdicts, allowed overrides, unread verdict and now its reports flag
- `internal/shedadapters/bouncer.go` lines 1796-1810: operatorSettles, the operator's ways to settle a hard-cap round
- `internal/shedadapters/bouncerdecision.go` lines 345-367: decideVerbs, the verb lines of a round's escalation brief
- `internal/loomcli/circling_test.go` lines 30-170: circlingFake and its deps, where the overrides field is set into the reading
- `internal/loomcli/wiringfamily_autonomy_test.go` lines 56-145: TestWiring_RunAutonomyForcesTheRunsKeysOverABeamHub, whose steps now assert the Bouncer's two hooks

## Batch 10-row-enforcement, attempt 1

Card 10 gives actionRow an enforcedBy field of type enforcement, set on every row; RowEnforcement is in export_test.go.
TestAutonomyLevels_ComparedOnlyInStopclass now also collects stopclass selectors in its one walk, skipping internal/beamcli/autonomytable.go.
Cards 13 and 15 still owe the table rendering of the field and the rules in the named role files.
Card 11: acceptHeld returns (held, cause, fix); circlingDeps gained primeBeamFile, the prime's Bolt beam.yaml, which tells an override's source apart.
circlingWayExtraRound now takes the slug and an accept clause; extraRoundWay picks the accept or the hand-on from the accept-held verdict.
The cold fixer renamed the Bolt directory name in circling_test.go's boltBeamFile to /hub/prime/beam.yaml, since the Bolt directory name is declared once.
Keep comment lines under 120 characters and one sentence per line.

Reads:
- `internal/stopclass/actions.go` lines 11-240: Action constants, the enforcement type and the start of actionTable, where each row's enforcedBy is set
- `internal/stopclass/levelscan_enforcement_test.go`: TestAutonomyLevels_ComparedOnlyInStopclass with its level scan and the enforcement scan over the same walk
- `internal/loomcli/circling.go` lines 62-150: the circlingWay constants, acceptHeld, extraRoundWay and circlingDeps
- `internal/loomcli/wiringfamily_pairhub_test.go` lines 296-400: the circling accept steps over the pair hub's real beam.yaml files

## Batch 13-resolved-autonomy-table, attempt 1

Card 13 passed its gate on the first run; the cold fixer only rewrapped three comments (autonomytable.go, cells.go, doc.go).
ResolveCells sets Source only when an override's verdict is the cell's verdict, so an unread place that narrows past an override shows UnreadPlace instead.
UnreadPlace is set only when the narrowed verdict differs from the shipped one.
The view's JSON carries cells, refused (name, value, source, way_forward) and unread_places (place, way_forward).
hubgeom.AutonomyTableKeys lives in internal/hubgeom/autonomytable.go for card 14's board render.
The docs/overview.md block was regenerated by a throwaway test, deleted before the commit.
Keep comment lines under 120 characters and one sentence per line.

Reads:
- `internal/stopclass/actions.go` lines 589-642: RenderActions, rowNames and the cell renderer.
- `internal/stopclass/cells.go`: Cell, Reading, AllowedOverrides, and now ResolvedCell and ResolveCells.
- `internal/beamcli/autonomytable.go`: the autonomy view, its JSON cell types, readAutonomy, autonomyViewOf and autonomyTable.
- `internal/beamcli/autonomytable_test.go`: the overview block comparison and the JSON cells test.

## Batch 14-autonomy-page, attempt 1

Card 14 passed its gate after the cold fixer fixed test expectations only.
boardengine.BeamModes gained RootCells and TableKeys; hubgeom.BeamModes fills them, and AutonomyWithRefusal returns an empty Overrides map, not nil.
The page, AutonomyPageFile and the link text live in internal/boardengine/autonomypage.go; renderFiles calls addAutonomyPage.
render.go stays at its ratchet entry, 1110 lines (maps.Copy replaced the design loop).
BoardSettingKeys lists beam.autonomy_cells, so a worktree-layer write of it re-renders the board;
TestConfigOverRealHub's write rows now run git clean -fdq in the Bolt checkout after their own assertions.
Keep comment lines under 120 characters and one sentence per line.

Reads:
- `internal/boardengine/beammodes.go` lines 20-70: BeamModes and BeamMode types; settingCells at about 324 builds the Settings table cells.
- `internal/boardengine/render.go` lines 120-160: renderFiles, where the rendered file set is built.
- `internal/boardengine/replay.go` lines 110-120: isBoardOverview, the replay's claim of overview files.
- `internal/hubgeom/beammodes.go` lines 37-93: BoardSettingKeys and BeamModes, which fills the modes.
- `internal/stopclass/actions.go` lines 589-674: RenderActions and the cell renderer that shows an override's source.
- `internal/configcli/boardrefresh_integration_test.go`: TestConfigWriteRerendersTheBoard, the config-write re-render cases.

## Batch 15-prose-names-rows, attempt 1

Card 15 passed its gate on the first run, with no fixer.
The orch role, role-run-calls, role-intake, role-beams, role-triage, board-policy and the two autonomy stencils name rows by id.
orch-role.md's table section now holds the cell rules, the `held` cell, the same-at-every-level sentence and the note-approval rule.
Of the autonomy stencils only run-notice and chase changed; gate-hold and answerer still name `beam.autonomy` or full autonomy on purpose.

Reads:
- `contracts/orchrole/orch-role.md`: the orch role, whose table section, run loop, knock-off and working rules named levels
- `contracts/orchrole/role-run-calls.md` lines 66-75: the hard-cap review-loop case with the drop-to-halts accept step
- `internal/heddleengine/board-policy.md` lines 6-37: the Autonomy section and the level-named note and task rules

## Batch 16-glossary-docs-pattern, attempt 1

Card 16 is prose only and passed its gate on the first run, with no fixer.
The overview's Autonomy section gained a cell-override paragraph before the per-task settings paragraph.
The full-autonomy glossary line and the overview's first Autonomy paragraph lost their Slack-only clause.

Reads:
- `docs/overview.md` lines 2354-2520: The Autonomy section: level paragraph, autonomy module prose, and the paragraph above the table block.
- `internal/stopclass/cells.go` lines 138-162: AllowedOverrides, the allowed verdict sets per cell.

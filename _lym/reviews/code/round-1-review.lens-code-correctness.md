```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete case through it.

## Per-function list

**autonomyengine**
- `Hand` at a halts reading: returns `OutcomeNotSent` with `errNotRunning` and sends nothing. Correct.
- `Hand` with a `LineTriageConclusion`: falls to the default branch and mails with verdict orch. Correct.
- `handTriage`:
  - Operator cell: mailed with verdict operator and the pane or board-and-slack reach. Correct.
  - Verb returns `ok`: `OutcomeStarted`, and `LeftOut` holds the slugs. Correct.
  - `agent-live`: `OutcomeDroppedAgentLive`. Correct.
  - `no-note`: `OutcomeDroppedNoNote` with the left-out slugs. Correct.
  - `agent-ended`: mailed with verdict orch and the refusal quoted. Correct.
  - `worktree-level`: verdict operator. The quoted line still asks to bundle and release (finding 4).
  - Verb prints no envelope: `OutcomeNotSent`. Correct.
- `startTriage` payload: the keys match `triageagent.StartPayload`. Correct.
- `mailOutcome`: no orch gives NotSent with `errNoOrch`; a failed mail gives NotSent. Correct.
- `runIntake`:
  - Zero interval: nothing. Correct.
  - Intake row at operator: nothing. Correct.
  - Inside the interval: nothing. Correct.
  - Verb refuses: returns false and the error, after `ListedAt` was written. Correct.
  - Agent started: no owed line. Correct.
  - No agent and no waiting issue: owes the line. Correct.
  - Waiting issues with no orch recorded: owes the line, keeps no memory, retried next interval. Correct.
  - Verb whose agent start fails with untrusted issues waiting: nobody is told of them (finding 2).
  - Intake record whose strand ended but which is not concluded: the verb replaces it (finding 1).
- `intakeStart.leftOut`: a failed issue matches whatever its trust; a waiting issue matches only while untrusted. Correct.
- `handIntakeConclusion`: a failed mail returns before the memory is written; a failed cache write is logged and the line still counts as mailed. Correct as its doc says.
- `Tick`:
  - At halts: returns empty. Correct.
  - Intake error: joined into the errors and owes still returned. Correct.
- `updateCache` and `readCacheField`: keep the other fields of the cache. The `offerDrafts` switch from `WriteJSON` no longer erases the intake and tidy memory. Correct.
- `handTidy`:
  - Empty `ReportPath`: mailed. Correct.
  - Report with no `## Removals` section: mailed with "removed no note". Correct.
  - Same slug listed twice: the second is skipped through the cache. Correct.
  - Verb fails midway: `OutcomeNotSent`, and the cache holds the earlier removals. Correct.
  - Re-handed after a mail whose memory was already deleted: misleading second mail (finding 3).
- `removeDone`:
  - Slug missing from the readings: skipped as "no open note". Correct.
  - Operator cell: skipped. Correct.
  - Get refused: skipped. Correct.
  - Remove refused: skipped with the refusal. Correct.
- `skipReason` with a Sketch-labelled note: "it is a Sketch". Correct.
- `skipReason` with a changed `revised`: "revised after" skip. Correct.
- `readRemovals`:
  - `- none`: no removals. Correct.
  - Two code spans: error. Correct.
  - Bad time: error. Correct.
  - Next heading: ends the section. Correct.
- `tidyMemory.text` with empty maps: "none". Correct.

**dobbyengine**
- `handOrPost`:
  - Module off: posts. Correct.
  - Mailed: nil. Correct.
  - NotSent with an error: wrapped. Correct.
  - Started or Dropped on a non-triage line: error. Correct.
- `moduleTick`:
  - Not a probe tick: nothing. Correct.
  - beam.yaml does not read: interval 0, the other timers run, and the read error is logged. Correct.
  - Owes the line: `LineOwed` set. Correct.
- `openNoteReadings`:
  - Nil `Triage.Notes`: nil map, so every removal is skipped. Correct.
  - Note whose chain did not read: left out. Correct.
- `postTidyLine`: with the module on and a report, readings are attached; a failed read returns an error and the line is retried. Correct.
- `postTriage`:
  - Started: left-out fresh and due notes marked listed. Correct.
  - DroppedNoNote: nothing marked, owed flag cleared, the episode logged. Matches D7.
  - DroppedAgentLive: notes stay fresh and owed. Correct.
  - Mailed: falls through to the seen marking. Correct.
  - NotSent: stays fresh. Correct.
- `sweepStep`:
  - Started: left-out notes swept. Correct.
  - Mailed: all swept. Correct.
  - AgentLive or NotSent: nothing swept. Correct.
- `moduleLine` reads `listed[0]`: the list is never empty, because a line goes only with a fresh or due note. Correct.
- `covered` with a "Decision for x:" title under the module row: not covered. Correct.
- `concludeIntake`:
  - Hand fails: the record stays and the line is retried. Correct.
  - Hand mails and then `Conclude` fails: the next tick hands the line again, a duplicate as the old post path also gave. Not new.

**board and verbs**
- `checkModuleWrite`:
  - Removing a note that a waiter depends on: the waiter's `depends_on` drop and its `revised` are both admitted. Correct.
  - Removing an open task: refused. Correct.
  - Upserting a note: refused. Correct.
  - Done entries the write prunes: admitted. Correct.
- `readIntakeLeaveOut`:
  - No payload: empty. Correct.
  - `null`: empty. Correct.
  - Unknown key: refused. Correct.
  - Wrong type: error. Correct.
- `intakeStart`:
  - An untrusted issue in `named_waiting`: left out and marked untrusted. Correct.
  - A recorded issue: skipped before the leave-out check. Correct.

**relay and stopclass**
- `relayengine dispatch` and `writeForward`:
  - Operator label: the reach stencil is read. Correct.
  - Any other label: reach blank. Correct.
- `stopclass.OperatorReach`:
  - Full, read: board-and-slack. Correct.
  - Full, not read: pane. Correct.
  - Halts: pane. Correct.

## Findings

1. **MEDIUM, design.** Location: `internal/autonomyengine/intake.go` (`runIntake`). The intake timer runs `lym board intake start` while an intake record of an ended strand is still unconcluded, and the verb replaces that record. The concluded agent's line is lost: its filed notes, closed issues, failed issues and waiting issues. This happens when the dobby's conclusion failed, for example with no orch recorded or a hand not sent, across an interval. The removed dobby `listIntake` listed nothing while any intake record stood.
   - Evidence: `internal/intakeagent/agent.go:66-90` (a record whose strand is gone is replaced).
   - Evidence: the removed `listIntake` check `if _, inFlight, err := intakeagent.ReadRecord(...); err != nil || inFlight` in diff 012, lines 361-364.
   - Evidence: `runIntake` in diff 007, lines 740-792, which has no record check.

2. **LOW, design.** Location: `internal/autonomyengine/intake.go` (`runIntake`). When the verb lists trusted issues but the agent fails to start, the verb answers an error envelope. `runIntake` returns at `!listing.OK`, so the untrusted issues waiting for vetting are never named to the orch while the start keeps failing. The removed `listIntake` posted the waiting line all the same on a failed start.
   - Evidence: diff 007, lines 765-767.
   - Evidence: removed code in diff 012, lines 398-401.

3. **LOW, design.** Location: `internal/autonomyengine/tidy.go` (`handTidy`). After a successful mail the module deletes the report's memory. If the dobby then fails to clear `State.Tidy`, the next tick hands the report again. Every already-removed note then reads as "it is no open note", and the orch gets a second mail saying nothing was removed and the done notes were skipped.
   - Evidence: diff 008, lines 316-321.
   - Evidence: `settleTidy` clears the state only after `postTidyLine` (diff 013, lines 700-720).

4. **LOW, design.** Location: `internal/autonomyengine/handover.go` (`handTriage`) together with `internal/dobbyengine/triage.go:561`. On a `worktree-level` refusal the module mails with verdict operator. The quoted line was built with `triageLine(module=true)`, so it still asks the orch to bundle the notes into tasks and release them. The removed dobby code rebuilt the line as a proposal line, because "the line must not also ask the orch to bundle the notes". Its test was changed to assert the release ask now (`OfTheWorktreesOwnLevelMailsTheLineWithTheRefusal`).
   - Evidence: diff 008, lines 286-291.
   - Evidence: diff 014, lines 284-288 (removed code) and lines 614-616 (the changed test).

No tool calls were made, and I created no throwaway repository.

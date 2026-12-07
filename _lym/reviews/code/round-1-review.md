---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/held.go#holdHeldRound
    summary: A failed hold, a failed held line or a crash after the Held record is written is never retried, and the orch still gets the info frame telling it to take no step, so a held round can stay neither held nor reported.
    fix: "In internal/autonomyengine/held.go, make the hold and the held line retry until each succeeds. Change relayRecord.Held (relay.go) from map[string]string to a map of halt key to a struct with the run's slug, the hold note, whether the hold succeeded and whether a held line is still owed. Write the entry before the hold, as now, but with both flags open. Then try Hold and the Slack post, and update the flags on success. Add a Tick step next to pruneHeld that tries again every entry whose hold or line is still open. Return true from holdHeldRound only once the hold has succeeded. On a failed hold, return false so dispatch gives the item its row's frame and the orch holds the run, as role-autonomy.md's 'Hold the run yourself only for a held round lym did not hold' says. Keep pruneHeld dropping entries of runs gone from the dobby. Unverified: whether tendercli.HoldRun's refusal for another machine's ownership can be told apart from other errors; if it can, stop retrying that refusal and leave the knock-off or held line standing alone, as D10 says. Add a step to TestModule_HoldsARoundTheTableHoldsAtFull where Hold fails once, and assert that the next Tick holds the run and that the held line goes out once."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/release.go#reaches
    summary: The release's cycle drop follows a project only through its own depends_on, while the board's cycle check follows a project to its member tasks, so a candidate that waits on the draft's project is kept and the board refuses the release on every tick.
    fix: "In internal/autonomyengine/release.go, make reaches walk a project to its member entries, as boardengine's Dependencies.waitsOn does (dependency.go:70-75: a project waits on the tasks and projects whose Project is its slug, not on its own depends_on). Build a members map from tasks in planReleases and pass it to reaches. Dependencies.waitsOn is unexported, so build the map in autonomyengine. Add rows to TestModule_ReleasesTheDraftTasksAtFull: a running task that waits on a project, and a draft member of that project that shares the running task's module label. Assert that the draft is released without the running task in its depends_on. Also add a running task that waits directly on a draft sharing its label, and assert that edge is left out too. Keep _lym/landing/summary.md:40 ('so the board's cycle check never refuses the write') only once this holds."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/release.go#release
    summary: release writes with SetDeps the depends_on the plan built from the tick's first reading, which replaces the whole list, so an edge another writer added between the reading and the write is lost.
    fix: "In internal/autonomyengine/release.go, keep in releaseUnit.Deps only the slugs the plan adds for each task, not the whole list. In release, after the GetTask re-read, write SetDeps(slug, the re-read task's DependsOn plus each added slug it does not already hold). Update releasedLine to name the depends_on the write left, or keep it naming the added slugs, and say which in its doc comment."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/release.go#releaseDrafts
    summary: planReleases counts every planned unit as released ahead before any write, so when an earlier unit's release is dropped, a later unit still gets a depends_on edge to a task that stays draft or parked, against D8's 'each task this pass releases ahead of it'.
    fix: "In internal/autonomyengine/release.go, have release report whether the unit was released. In releaseDrafts, collect the tasks of each dropped unit. Before a later unit's writes, remove from its added depends_on every slug in that set that the plan added only because it was released ahead. A slug that is running or already released stays. Record each added edge with the reason it was added, either as a released-ahead flag or as a separate list per task, so the filter can tell the two kinds apart."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/triageagent.go#markTriageListed
    summary: Every note a sweep line listed enters Triage.Swept whatever its outcome, so a note the agent left waiting, a note carrying depends_on that the guard refuses, a note parked at the read and unparked later, and a note whose triage_skip the orch clears are never swept again and stay notes with nobody told.
    fix: "In internal/dobbyengine, stop listing swept notes forever. Replace TriageState.Swept with a map of slug to the time its sweep line was listed, under a new JSON key such as swept_at; the old swept key is a list and cannot decode into a map. Fill it in markTriageListed's sweep branch with the agent's start time, which TriageAgentState.Deadline minus the timeout does not give, so add a Started field to TriageAgentState. In sweepCandidates, take a swept note again once beam.triage_wait_h has passed since its sweep. Keep advanceTriage dropping gone notes from the map. Restore role-triage.md's sentence that a note whose skip you clear comes back on a later sweep line. Add a step to TestTriageAgent/ASweepLineTakesTheNotesTriageDidNotTakeOnce that ticks past the wait after the settle and asserts that research-note is swept again."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/heddleengine/board-policy.md:28
    summary: The shipped ly:board-policy, which role-autonomy.md still points the orch to, says that under full the orch bundles every note, releases those tasks and every draft task, and makes motif tasks itself. The reworded role-autonomy.md now says lym does this and the orch takes none of these steps.
    fix: "In internal/heddleengine/board-policy.md, rewrite the 'Under full' exception (lines 30-35) to match the new Releasing notes section. Under full, the triage agent bundles notes into draft darn or motif tasks, and lym releases every draft task and sets its depends_on. The orch bundles into draft tasks only the notes of a line the triage agent hands on, sets no depends_on and releases none. Change line 24's 'bar the orch's full-autonomy releases (Tasks)' to name lym's full-autonomy bundling and release."
  - id: F7
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/autonomyengine/release.go#planReleases
    summary: D8 asks for the pass's project rule, which released a task in the project the hub's board rules name for bundled fixes on its own. The release drops that exception, so such a task waits for every draft member of that project and is released with all of them, and no parent call records the drop.
    fix: "Leave the code in place and defer to the run's parent, who either accepts the dropped bundled-fixes exception, or has the board config name the bundled-fixes project in a structured key so the release can treat that project's tasks as released on their own. The board config holds no such key today, so the fixer cannot build the second choice alone."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:98
    summary: The change description calls the door two-way, but the diff lets lym delete board notes at full through the tidy agent, release tasks and write their depends_on on the shared board, and changes what beam.autonomy full lets lym do. Reverting the code restores none of that board state.
    fix: "In _lym/landing/summary.md's Merge danger section, set the Door line to '**Door:** one-way' and the Blast radius line to '**Blast radius:** hub', since the diff can break the shared board's entries as well as runs under autonomy."
  - id: F9
    severity: MEDIUM
    class: scope
    origin: lens:code-tests
    location: internal/autonomyengine/release_test.go#TestModule_ReleasesTheDraftTasksAtFull
    summary: No test pins the D5 clause, which re-reads each draft and drops a release the board refuses. A break releases a task whose status changed since the reading, such as one that started a run, and clears its run status.
    fix: "In TestModule_ReleasesTheDraftTasksAtFull, add a step where one draft's release is refused by the board, and assert that it stays draft and that across two ticks exactly one hub event records the dropped release. Unverified: which board state refuses the release without the plan skipping it first. A draft task whose stored depends_on names a slug the board does not hold, written through boardkit.WriteBoard, is one candidate; check that SetDeps or the release refuses it before you rely on it."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/release.go#release
    summary: The re-read checks the draft status but not the park, so a draft parked between the reading and the write gets its depends_on written under a why reading 'released <slug>', and then the release is refused and dropped.
    fix: "In internal/autonomyengine/release.go, after the GetTask re-reads, read the tasks with board.ListTasksFull and drop the unit when boardengine.NewParks(tasks).Of reports a park for any of its tasks or its project. Also give the SetDeps writes a why naming the depends_on step, such as 'depends_on for the release of <slug>: ...', rather than 'released <slug>:'."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbyautonomy.go#heldRoundReading
    summary: The module's own failure to read the escalation facts is turned into an unread-input round, so the run is held over what may be a transient read error, with a note and a Slack line that say review round 0 was escalated over an input that could not be read.
    fix: "In internal/beamcli/dobbyautonomy.go's heldRoundReading, return the EscalationFacts read error as the error rather than as facts with Unreadable set. holdHeldRound then logs it and does not hold, so a later notice of the same halt tries again. Update the function's doc comment, which says an escalation record that does not read is held."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/autonomy/autonomy-kind-triage.md:4
    summary: The diff now gives a triage item whose row reads lym, a sweep hand-on included, the orch frame, but this kind stencil still asks for draft darn tasks only, never allows a motif draft, and never says to set no depends_on and release none.
    fix: "In contracts/stencils/autonomy/autonomy-kind-triage.md, cover sweep lines as well, allow a draft motif task for a note that needs a Discussion, and state that the tasks get no depends_on and are not released, since lym does both."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/heddleengine/glossary.md:17
    summary: The glossary defines the triage agent as bundling a [dobby triage] line's notes into draft darn tasks only, but it now also takes sweep lines and makes draft motif tasks.
    fix: "In internal/heddleengine/glossary.md, reword the triage agent entry: the agent takes a [dobby triage] line or a sweep line over the notes triage did not take, and bundles the notes into draft darn or motif tasks or marks a note triage_skip."
  - id: F14
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: contracts/stencils/beam/beam-template-triage-agent.md#When to escalate
    summary: D8's skip list leaves out a note whose work needs a project or profile wide, but the sweep lists such a note and the agent's stencil escalates it, so one such note hands the whole sweep line on to the orch.
    fix: "In contracts/stencils/beam/beam-template-triage-agent.md, have the agent report a note whose work needs a project or profile wide as waits, rather than escalating the line over it. Keep the escalation for a note that needs the view across runs."
  - id: F15
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/autonomyengine/module.go#dispatch
    summary: dispatch settles unanswered every question of a run the module holds. D10 licenses only the hold, the held line and the absence of an orch notice for the hold; closing an agent's open question in creel is an effect no decision asks for.
    fix: "In internal/autonomyengine/module.go's dispatch, remove the SettleUnanswered branch for held items, and send a held run's question the way any other question goes. Keep the info frame. Drop the matching sentence from the dispatch doc comment and from the package doc, and drop 'a question from a held run is settled unanswered' from _lym/landing/summary.md."
  - id: F16
    severity: LOW
    class: design
    origin: handler
    location: internal/autonomyengine/held.go#holdHeldRound
    summary: "D10 holds a settle: operator halt 'the same way' as a hand-on, whose note names the open BLOCKING findings or the unread input, but the settle: operator note names only the halt key."
    fix: "In internal/autonomyengine/held.go's settle: operator branch, call m.deps.HeldRound when it is set, and use its note when it reads one. Fall back to the current halt-key note only when HeldRound is nil, errs or reads nothing."
  - id: F17
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/stencils.go:725
    summary: The doc comment on BeamTemplateTriageAgent says the session takes one [dobby triage] line and makes draft darn tasks, but the template now also serves sweep lines and motif drafts.
    fix: "In contracts/stencils/stencils.go, reword the BeamTemplateTriageAgent doc comment to say the session takes one [dobby triage] line or sweep line and bundles its notes into draft darn or motif tasks."
---

### [MEDIUM] A failed hold or held line is never retried

**Location:** internal/autonomyengine/held.go#holdHeldRound

**Issue:** The halt key enters `relayRecord.Held` before `Hold` runs. Any later item of that halt then returns true at the `record.Held` check without holding or posting. Three things can therefore be lost for good:

- a hold that fails for any reason, not only the ownership refusal D10 names;
- a Slack post that fails;
- both, after a crash between the record write and the hold.

Whatever happened, `dispatch` gives the item the info frame. The new `role-autonomy.md` text tells the orch to take no step on such a notice and to post no held line of its own. So a held round can stay neither held nor reported to the operator.

### [MEDIUM] The release's cycle drop misses a project's members

**Location:** internal/autonomyengine/release.go#reaches

**Issue:** `reaches` follows a project through its own `depends_on`. The board's cycle check follows a project to its member tasks (`boardengine/dependency.go:70-75`, `layer.go` DFS). Take a running task that waits on project P and shares a module label with P's draft member D. The plan adds D→running task, and the board refuses the write as a cycle. That happens on every tick, and `dropRelease` records it only once. D8 asks the release to drop such a candidate, and the change description claims the board's check never refuses the write.

### [MEDIUM] SetDeps overwrites edges added during the tick

**Location:** internal/autonomyengine/release.go#release

**Issue:** `SetDeps` replaces a task's `depends_on`. `release` writes the list the plan built from the tick's first `ListTasksFull`, and the `GetTask` re-read checks only the status. An edge an operator or orch adds in between is silently removed, which can let two tasks on one package run at once.

### [MEDIUM] Later releases can wait on a dropped release

**Location:** internal/autonomyengine/release.go#releaseDrafts

**Issue:** `planReleases` marks every planned unit as released ahead before any write runs. When an earlier unit's release is dropped, because its re-read is no longer draft, a park was set or the board refused it, later units still name it in their `depends_on` and are released. They then wait on a draft or parked task. D8 names only tasks this pass releases ahead.

### [MEDIUM] Swept notes are never swept again

**Location:** internal/dobbyengine/triageagent.go#markTriageListed

**Issue:** On a sweep agent's settle or hand-on, every listed note enters `Triage.Swept`, whatever its outcome, and `sweepCandidates` never takes a swept note again. These notes stay notes for good:

- a note the agent reports `waits`, which includes a note carrying `depends_on`, since the triage guard refuses its promote;
- a note parked at the agent's read and unparked later;
- a non-covered note whose `triage_skip` the orch clears later.

The orch's Releasing notes pass, which used to pick these notes up, is gone. The diff also removed `role-triage.md`'s line saying a note whose skip is cleared returns through that sweep.

### [MEDIUM] ly:board-policy still gives the orch the release

**Location:** internal/heddleengine/board-policy.md:28

**Issue:** The shipped board policy says that under full the orch bundles every note into darn tasks, releases them and every draft task, and makes motif tasks. The reworded `role-autonomy.md` says lym does all of this and points the orch to `ly:board-policy` for what bundling follows. So the orch reads two contradicting rules.

### [MEDIUM] The bundled-fixes project exception is dropped

**Location:** internal/autonomyengine/release.go#planReleases

**Issue:** D8 keeps "the pass's project rule". The deleted pass released a task in the project the hub's board rules name for bundled fixes on its own. The release now sends such a task through its project: it waits for every draft member of that project, then goes with all of them. The change description names this as its own design call, and no parent record covers it. Nothing in the board config names the project, so only the parent can settle it.

### [MEDIUM] The merge-danger door is called two-way

**Location:** _lym/landing/summary.md:98

**Issue:** The diff lets lym remove board notes at full through the tidy agent, release draft tasks and write their `depends_on` on the shared board, and widen what `beam.autonomy: full` lets lym do. A revert of the code restores none of the board state those writes change, so the door is one-way. The blast radius reaches the hub's board as well as autonomy.

### [MEDIUM] The D5 re-read and refusal drop are untested

**Location:** internal/autonomyengine/release_test.go#TestModule_ReleasesTheDraftTasksAtFull

**Issue:** No test reaches the path where the re-read finds a task no longer in draft, or where the board refuses the release. Both guard a wrong release: the release write sets a nil status, which would clear a run status that a task gained since the reading.

### [LOW] A parked draft gets a depends_on write that says it was released

**Location:** internal/autonomyengine/release.go#release

**Issue:** The re-read does not check the park. A draft parked between the reading and the write gets its `depends_on` written with the why `released <slug>: …`, and then the board refuses the release. The board's event record then claims a release that never happened.

### [LOW] The module's own read error holds the run as an unread input

**Location:** internal/beamcli/dobbyautonomy.go#heldRoundReading

**Issue:** An `EscalationFacts` read error becomes facts with `Unreadable` set and `Round` 0. `RoundHeld` holds every such round, so a transient read failure holds the run permanently, since the halt is recorded as held. The note and the Slack line say review round 0 was escalated over an unread input.

### [LOW] The triage kind stencil still asks for darn tasks only

**Location:** contracts/stencils/autonomy/autonomy-kind-triage.md:4

**Issue:** `instructionOf` now gives a triage item whose row reads lym, such as a triage or sweep hand-on, the orch frame filled with this stencil. The stencil allows no motif draft and never says the tasks take no `depends_on` and stay unreleased. `role-triage.md` and `role-autonomy.md` now say both.

### [LOW] The glossary's triage agent entry is stale

**Location:** internal/heddleengine/glossary.md:17

**Issue:** The entry says the agent bundles a `[dobby triage]` line's notes into draft darn tasks. It now also takes sweep lines and makes draft motif tasks.

### [LOW] A note that needs a project or wide escalates the whole sweep line

**Location:** contracts/stencils/beam/beam-template-triage-agent.md#When to escalate

**Issue:** D8 lists, among the notes the sweep skips, a note whose work needs a project or profile `wide`. Telling such a note apart takes judgment, so the agent is the one to leave it out. The stencil instead tells the agent to escalate when a note needs a project or `wide`, which hands the whole sweep line on to the orch.

### [LOW] Questions of a held run are settled unanswered

**Location:** internal/autonomyengine/module.go#dispatch

**Issue:** For a held run, `dispatch` settles the agent's question unanswered in creel and sends it on as a post. D10 asks for the hold, the held line and no orch notice for the hold. It does not ask for closing the agent's open question.

### [LOW] The settle: operator hold note names no findings

**Location:** internal/autonomyengine/held.go#holdHeldRound

**Issue:** D10 holds a `settle: operator` halt "the same way" as a hand-on, whose hold note names the open BLOCKING findings or the unread input. The `settle: operator` branch's note names only the halt key and the resume command, though `HeldRound` could read the round's findings.

### [NIT] The triage-agent template's doc comment is stale

**Location:** contracts/stencils/stencils.go:725

**Issue:** The `BeamTemplateTriageAgent` comment says the session takes one `[dobby triage]` line and makes draft darn tasks. The template now also serves sweep lines and motif drafts.

## Rejected

- code-tests' MEDIUM on the untested `tidy-remove-note` gate: the only observable is the rendered stencil text, and this rubric counts a new assertion on a stencil's static prose as a finding of its own. The gate is one `stopclass.Decide` call whose row `TestDecide_ActionRows` pins.
- code-tests' MEDIUM on the untested cycle drop: folded into F2, whose fix adds the test rows.
- code-tests' LOW on the untested settle-unanswered branch for a held run's question: a break forwards a question that the orch can answer, which loses no data and lands no wrong code, so the rubric gives it no test finding. F15 asks to remove the branch.
- code-scope's LOW on the sweep living in the dobby rather than the autonomy module: D8's sweep runs as asked. The triage agent's start, its one-agent bound and its conclusion live in the dobby, as the change description says, and no observable behaviour differs. A finding asking only for the parent to rule on placement changes nothing in the diff.

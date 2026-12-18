---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/dobbyengine/triageagent_test.go#TestTriageAgent
    summary: No test pins that a line read as taken is never restarted, nor that a taken reading resets the restart cap, and Runner.PromptTaken has no test at all; a break there ends working agents and reruns their notes.
    fix: "In TestTriageAgent's subtest AnAgentWhoseLineNeverReachedItsIdleSessionIsRestartedTwice (internal/dobbyengine/triageagent_test.go), or a sibling subtest, add two assertions. (1) With f.reading = TriageLineReading{Taken: true, Idle: true}, tick past triageLineGrace and assert len(f.payloads) == 1 and f.shuttle.stopped is empty. (2) After the cap is reached at the end of the existing subtest, set f.reading to Taken for one tick, then back to Idle, tick past the grace, and assert a fourth start and a stop of the standing strand, showing the taken reading reset the count. For PromptTaken, add one table test in internal/shuttleengine over a run record and an events file. Its rows: an empty PromptLine reads taken; a turn start past PromptOffset whose instruction is the prompt line reads taken; a turn start with another instruction alone reads untaken; a PromptOffset past the file's end fails. Unverified: which existing shuttleengine test helper writes a run record FindRun resolves together with an events file the engine parses. No existing test references promptTurnStartedSince or turnStartMatchedSince, so the fixer must find that helper among the DeliverPendingPrompt or readiness tests."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/dobbyengine/triageagent.go:199
    summary: "The check and restart run on every triage agent before its deadline, while the Goal's Idea limits them to a line started on a triage strand that is already live. The writer dropped that condition on their own reading, and no parent ruling covers it."
    fix: "Leave the code in place and defer this to the run's parent. The parent rules whether the Idea's already-live condition covers every started agent. The diff's reading holds: internal/triageagent/agent.go:232 starts every agent through StartNamed, and internal/triageagent/shuttle.go:29 calls runner.Start, which opens a fresh strand, so the literal condition never holds. The other choice is to narrow the check to a condition the parent names."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/triageagent.go:243
    summary: "A line that was pasted but never submitted sits in the input box as a draft. SessionIdle reads that pane as held, not idle, so the grace restarts on every tick and the agent stands until its deadline."
    fix: "In runnerAgentShuttle.LineUndelivered (internal/beamcli/dobbyagents.go:56-60), treat a probe whose Draft is set as undelivered too: return TriageLineReading{Idle: probe.Idle || probe.Draft}. Update the LineUndelivered doc comment and the TriageLineReading.Idle field doc to say a held box holding a draft counts as idle. Unverified: whether a draft other than the prompt line should also count. IdleProbe carries only the Draft flag, not the text, so the narrower check would need the draft text from the readiness reading."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/triageagent.go:275
    summary: finishUndeliveredRestart logs a failed write on the triageAgentFailures episode but never recovers it on success, so the episode stays failed and swallows the next failure's log line.
    fix: "In finishUndeliveredRestart, after the error branch returns and before d.triageUndeliveredStrand is cleared, call stepFailed(&d.triageAgentFailures, d.geom.WorktreeName, \"\", nil). settleTriageAgent and postTriageHandOn already do the same on success."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:2659
    summary: "The overview's triage-agent passage still lists only a settle, an escalate, an unreadable report and the deadline as the ways an agent ends. It says nothing of the new restart of an agent whose idle session never started its line."
    fix: "In docs/overview.md, after the line \"An escalate, an unreadable report and the deadline hand the line on to the orch, ...\" and its continuation, add one sentence. It says that before the deadline the dobby ends an agent with no report whose idle session never started its line, removes its record with its notes unmarked so the line goes again, and does so a capped number of times."
  - id: F6
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/triageagent.go:248
    summary: "Past the restart cap, the line saying the agent stands until its deadline is logged again each time a held reading turns idle, so a flapping pane repeats it."
    fix: "In restartUndeliveredTriageAgent, log the cap line only once per strand. Keep a daemon field, such as triageCapLoggedStrand, set to agent.StrandGUID when the line is logged, and log only while it differs from agent.StrandGUID. Declare the field beside the other triage fields in internal/dobbyengine/loop.go."
  - id: F7
    severity: NIT
    class: consistency
    origin: handler
    location: internal/dobbyengine/triageagent.go#restartUndeliveredTriageAgent
    summary: "The doc comment states its contract through other named symbols: Agent.LineUndelivered, triageLineGrace and triageLineRestarts. It also restates the owed-line rule, which finishUndeliveredRestart implements. Scribe's self-contained rule allows neither."
    fix: "Reword the doc comment of restartUndeliveredTriageAgent without the other symbols' names: the reading of the line, a grace of a few minutes, a capped number of restarts. Drop the two lines on triage and sweep lines owing a line, which finishUndeliveredRestart's own comment carries. Keep the sentences on the failure and resume paths."
---

### [MEDIUM] The taken branch and PromptTaken have no test

**Location:** `internal/dobbyengine/triageagent_test.go#TestTriageAgent`

**Issue:** The new subtest drives only the idle and held readings: the fake's zero value, and `{Idle: true}`.
No row reads `Taken: true`.
So no test pins either guard against a false restart.
The first guard is that a line read as taken is never restarted, whatever its idle state.
The second is that a taken reading resets `triageLineRestarts`.
`shuttleengine.Runner.PromptTaken` has no test either, and the change description says nothing ran it against an events file.
A break in either guard would end a working agent after its grace.
Its notes, left unmarked, would then go to a new agent that redoes board writes the first one already made.
That is a break in board state the test-economy rule counts as critical, so this is MEDIUM.

### [MEDIUM] The already-live condition was dropped without a ruling

**Location:** `internal/dobbyengine/triageagent.go:199`

**Issue:** The Idea says: "When the dobby starts a triage line on a triage strand that is already live, it checks that the agent took the line".
The diff checks every agent before its deadline.
The change description justifies this: every start opens a fresh strand, so the literal condition never fires.
The code bears that out: `triageagent.Start` goes through `StartNamed`, and that calls `runner.Start`.
Under that reading the diff is the only way to cover the Seen case.
Still, the narrowing in the Goal is the parent's to read, not the writer's.

### [LOW] A line stuck as a draft is never restarted

**Location:** `internal/dobbyengine/triageagent.go:243`

**Issue:** `SessionIdle` reads a box that holds text as held, with `Draft` set (`readiness.go:163-165`, `session.go:408`).
A deferred prompt whose paste landed but whose submit was dropped therefore reads untaken and not idle.
The grace restarts on every tick, and the agent stands until its deadline.
The Seen pane was idle with an empty attempt directory, and the record does not say whether its box was empty.
So this is a gap next to the Seen case, not the Seen case itself.

### [LOW] The restart's success leaves its failure episode open

**Location:** `internal/dobbyengine/triageagent.go:275`

**Issue:** A failed write in `finishUndeliveredRestart` calls `stepFailed` on `triageAgentFailures`.
The success path never calls it with a nil error, unlike `settleTriageAgent` (`:340`) and `postTriageHandOn` (`:495`).
`logger.Episode` logs only the first failure of an episode (`intake.go:160-166`).
So the next failure on that episode, from any triage-agent step, goes unlogged until some other step recovers it.

### [LOW] The overview does not mention the restart

**Location:** `docs/overview.md:2659`

**Issue:** The triage-agent passage describes when the dobby removes the record, and how an agent's line is handed on.
It names a settle, an escalate, an unreadable report and the deadline, and nothing of the new restart.
The package docs (`dobbyengine/doc.go`, `beamcli/doc.go`, `shuttleengine/doc.go`) were updated, and the overview was not.

### [NIT] The cap line repeats on a flapping pane

**Location:** `internal/dobbyengine/triageagent.go:248`

**Issue:** A held reading clears `triageUndeliveredStrand` (`:243-244`).
So once the cap is reached, every turn from held back to idle runs the first-reading branch again and writes the same log line again.

### [NIT] The restart's doc comment leans on other symbols

**Location:** `internal/dobbyengine/triageagent.go#restartUndeliveredTriageAgent`

**Issue:** The comment is eleven lines long.
It defines the restart through `Agent.LineUndelivered`, `triageLineGrace` and `triageLineRestarts`.
It also restates the triage-versus-sweep owed rule, which belongs to `finishUndeliveredRestart`.

## Rejected

- The Root-Cause trailer names a missing re-send rather than a symptom, and the diff removes that defect. The Idea itself asks for the detect-and-restart fix, so how the provider came to drop the line is not this diff's subject.
- The dobbyengine `doc.go` lines merged to stay at the 1000-line cap keep their wording. Line breaks are the comment lint's to judge, and a net-zero change to a file the cap lists does not grow it.
- False restarts of a slow but working agent: the triage record is written only after `StartNamed` returns, which is after the prompt is sent (`agent.go:221-237`). So the skill-load turns never reach a reading. A taken line or a busy session resets the grace, and only two minutes of idle readings with the line untaken restart the agent.
- The check runs on every tick of the agent's life. Once the line reads taken, each tick costs one read of the events file and no pane capture. No defect.

## Focus departures

- "internal/dobbyengine/triageagent_test.go: do the new tests cover the idle-and-undelivered restart, the delivered case with no restart, and the fresh-strand case?" There is no fresh-strand case to cover, since every start opens a fresh strand (see F2). The delivered case is uncovered and is raised as F1.

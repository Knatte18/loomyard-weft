---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: "internal/shuttleengine/cutoffstart.go#readCutOffStart"
    summary: "A stop that records but fails to remove the strand is never retried, so the idle session stands for good after the orch was told lym ends it."
    fix: "In readCutOffStart's `pending` closure, drop the condition `rs.Outcome == runOutcomeRunning`, so a record that still reads StartPending under a free start lock counts whatever its outcome. CutOffStarts already drops every run whose strand is untracked or not removable, so a run whose teardown worked is not listed, and StopStrand on a terminal record keeps its outcome and still removes the strand (recordStop leaves a terminal record, then removeStrandIfPresent runs). Say in CutOffStarts' doc comment that a run already recorded as ended is listed while its strand still stands. Extend TestCutOffStartStep_NamesAndEndsOnlyASessionWhoseStartWasCutOff in internal/dobbyengine/intake_test.go: after the unsent-line step, set `h.reed.RemoveErr` for one step and expect an error with the strand still in `h.reed.Strands`, then clear it and expect the next step to remove the strand with still only one line posted."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: "lens:code-affected-set"
    location: "internal/dobbyengine/cutoffstart.go#cutOffStartRoles"
    summary: "The role list omits the run relay's answerer, a cold agent the dobby starts in its own worktree through the same shared start and that no other process resumes."
    fix: "Add `agentname.RoleAnswerer` to cutOffStartRoles and import internal/agentname, which this package already imports in piecer.go. Do not import internal/relayengine for its AnswererRole, since relayengine imports dobbyengine; AnswererRole is defined as agentname.RoleAnswerer. The existing way-forward text holds for it: the relay's mailbox read is not acknowledged until the question is handled, so a restarted dobby reads the question again and starts another answerer."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: "lens:code-scope"
    location: "internal/beamcli/dobbydeps.go#hubDobbyDepsStarting"
    summary: "A describer cut off in a root-driven beam's worktree is never found, since the step looks only in the dobby's own worktree and that beam runs no dobby."
    fix: "Wire deps.CutOffStarts to an adapter in internal/beamcli that satisfies dobbyengine.CutOffStartShuttle over the dobby's own worktree and over each worktree deps.DrivenBeams lists. Its CutOffStarts asks a runnerAgentShuttle per worktree, built with lymcwd.NamedWorktreeForWrite(prime.HubPath, slug) as drivenDescriber does and kept per slug, and remembers which shuttle listed each strand GUID. Its StopStrand goes to that shuttle. One beam that fails must not hide the starts of the others: return the starts found beside the joined errors, which needs the step to act on both (see F6). Update the doc comment of Deps.CutOffStarts and the cut-off paragraph of internal/dobbyengine/doc.go to name the driven beams."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: "lens:code-scope"
    location: "internal/loomshed/samplersession.go#ensureSession"
    summary: "The Sampler-Session and PR-Review sessions share the fault: a driver killed inside StartSession leaves an unrecorded session, and the re-entry starts a second one beside it."
    fix: "In ensureSession of internal/loomshed/samplersession.go and of internal/landingshed/prsession.go, right before StartSession, call CutOffStarts with the row's own role (samplerengine.Role, and string(agentconfig.RolePRReviewer)), end each returned strand with StopStrand, and log each with logger.Warn naming the strand and that its start was cut off. A failed listing or stop is logged and does not hold the start. Add `CutOffStarts(roles []string) ([]shuttleengine.CutOffStart, error)` to the SamplerSessions and prSessions interfaces, which *shuttleengine.Runner already satisfies, and to their test fakes: fakeSamplerSessions in internal/loomshed/samplersession_test.go is one, and the fake of prSessions is unverified, since its file was not read. No new top-level test is needed."
  - id: F5
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: "internal/dobbyengine/cutoffstart.go#cutOffStartLine"
    summary: "The line says the session has no task, which is false for a piecer, whose launch line carries its prompt, and for any agent killed after its prompt went out but before the mark was cleared."
    fix: "Keep ending the session, since no record names an agent whose start did not return, but make the text true. Word the line as: the start of the agent <name> was cut off before it finished, so no record names the agent and lym ends its session; it may already have begun its task. Keep the way-forward part. In the intake agent's way forward, also say to check the board for notes it may have filed. Correct the same claim in the comments: RunState.StartPending in internal/shuttleengine/rundir.go is true until the start has finished, which for a launch with an empty PromptLine is after the session has its task; the sentence `Such a session waits for a task nobody will send it.` on Runner.CutOffStarts; the headers of both cutoffstart.go files; and the Cut-off starts section of internal/shuttleengine/doc.go."
  - id: F6
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: "internal/shuttleengine/cutoffstart.go#CutOffStarts"
    summary: "One run directory whose start lock cannot be probed makes CutOffStarts return nothing, so every other cut-off start stays hidden on every probe tick."
    fix: "In Runner.CutOffStarts, collect each readCutOffStart error and go on, then return the listed starts beside errors.Join of the collected errors, also on the early return with none cut. State in the doc comment that the starts returned beside an error are valid. In cutOffStartStep (internal/dobbyengine/cutoffstart.go), do not return on the listing error: put it in `failures` and handle the starts that were returned."
  - id: F7
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: "internal/shuttleengine/cutoffstart.go#recordStartFinished"
    summary: "When the mark cannot be cleared, the teardown reads as a retryable start, so a second agent can launch after the first already took its prompt."
    fix: "In recordStartFinished, take the result and error of abandonStartup, set `run.startupStrandRemoved = false`, and return them. startRetryable in internal/shuttleengine/startupsetup.go requires that field, so the start is not launched again; endStoppedRelaunch leaves the field false for the same reason. Say in the doc comment that such a start is not launched again."
  - id: F8
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: "contracts/stencils/autonomy/autonomy-kind-notice.md:2"
    summary: "The orch's instruction for a dobby notice says it asks for no step bar the listed cases, and no case covers the new line, which asks the orch to start the intake agent again."
    fix: "Add a case to the stencil after the `[dobby piecer]` one: a `[dobby cut-off start]` line names an agent whose start was cut off and whose session lym ends; where the line names a command to start the agent again, run it unless such an agent already runs."
  - id: F9
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: "docs/overview.md:1283"
    summary: "The overview's dobby section lists the lines a dobby sends and the agents it ends, but not the cut-off start step or its line."
    fix: "After the sentence on the prime's dobby concluding the intake agent, add that every dobby ends the session of a cold agent whose start was cut off, after one `[dobby cut-off start]` line to the nearest live orch naming the agent and the way forward."
  - id: F10
    severity: NIT
    class: consistency
    origin: "lens:code-affected-set"
    location: "internal/dobbyengine/intake_test.go:1"
    summary: "The file header says what the tests pin and leaves out the cut-off starts the file now also pins."
    fix: "Add one line to the header: it also pins the end of an agent session whose start was cut off."
---

The mechanism is sound for the case the board entry reports.
A start holds a lock the operating system frees at its death, and its record reads pending until the start is done.
The dobby then names the session and ends it, and the test shows a start still going on and a finished one left alone.
No finding is BLOCKING.
The MEDIUM findings are one failure path that loses the retry, three starts with the same fault that stay uncovered, and a line that can be false.

This was a review by reading: no test or gate was run.

### [MEDIUM] A failed strand removal is never retried

**Location:** `internal/shuttleengine/cutoffstart.go`, `readCutOffStart`

**Issue:** `StopStrand` goes through `stopRecorded` in `stop.go`, which writes the outcome `stopped` first and removes the strand after.
When reed's status read or the removal fails, `cutOffStartStep` returns an error and keeps the GUID in `cutOffPosted`, so the design means to try again.
The next probe tick requires the outcome `running`, so the run is no longer listed, the step reads as recovered, and the session stands idle.
A start killed inside `abandonStartup`, between `finalize` and the strand's removal, is hidden the same way.

### [MEDIUM] The answerer is missing from the role list

**Location:** `internal/dobbyengine/cutoffstart.go`, `cutOffStartRoles`

**Issue:** The relay's answerer starts through a `runnerAgentShuttle` over the dobby's worktree (`internal/beamcli/dobbyrelay.go`, `relayAnswererDeps`).
`startAnswerer` in `internal/relayengine/answerer.go` records it only after the start returns.
A dobby killed in between leaves an idle answerer that no record names, and the step does not ask for its role.
It meets the list's own criterion, and the entry asks for the fix wherever other starts share the fault.

### [MEDIUM] A describer in a root-driven beam is never looked for

**Location:** `internal/beamcli/dobbydeps.go`, `hubDobbyDepsStarting`

**Issue:** `drivenDescriber` starts the describer in the driven beam's worktree, which runs no dobby.
`CutOffStarts` is wired over the dobby's own worktree alone, so a cut-off start there is neither named nor ended.
The change description states this as a limit, but the board entry does not grant one.

### [MEDIUM] The Sampler-Session and PR-Review sessions keep the fault

**Location:** `internal/loomshed/samplersession.go`, `ensureSession`, and `internal/landingshed/prsession.go`, `ensureSession`

**Issue:** Both rows record the strand only after `StartSession` returns.
A driver killed inside the start leaves a session no record names, and the re-entry then starts a second one.
The code's own comment on a failed record write names this outcome.
The change description leaves out a run's step agents because a later step attaches to them, but `attach.go` says an unawaited run is never attached.

### [MEDIUM] The line can claim there is no task when there is one

**Location:** `internal/dobbyengine/cutoffstart.go`, `cutOffStartLine`

**Issue:** With no skills, Claude's launch line carries the prompt and `PromptLine` is empty.
`internal/agentconfig/template.yaml` gives the piecer no skills, so a piecer is at work through the whole pending window.
Every other listed role has the same state between its submitted prompt and the cleared mark.
Ending the session is right, since its starter never recorded it.
The line then tells the orch something false, and hides that the agent may have acted.

### [LOW] One failed lock probe hides every other cut-off start

**Location:** `internal/shuttleengine/cutoffstart.go`, `CutOffStarts`

**Issue:** The scan returns at the first probe error with no starts, while an unreadable record is only skipped.
A single damaged run directory then stops the step on every probe tick.

### [LOW] A failed clear of the mark can launch a second agent

**Location:** `internal/shuttleengine/cutoffstart.go`, `recordStartFinished`

**Issue:** The teardown ends as `OutcomeDied` with the strand removed, which `startRetryable` accepts.
That rule is for a provider that died before its first input, and here the prompt was already delivered.

### [LOW] The orch's notice instruction does not cover the new line

**Location:** `contracts/stencils/autonomy/autonomy-kind-notice.md:2`

**Issue:** The stencil says a notice "asks for no step, bar the cases below".
For the intake agent the new line asks for one, and no case names it.

### [LOW] The overview does not name the new step

**Location:** `docs/overview.md:1283`

**Issue:** The dobby's section lists its lines and the agents it concludes.
The diff documents the new step only in the package doc.

### [NIT] The test file's header is incomplete

**Location:** `internal/dobbyengine/intake_test.go:1`

**Issue:** The header lists what the file pins, and the new test's subject is not in it.

## Rejected

- A kill between `AddStrand` and the first `saveRunState` leaves an unrecorded session (lens code-scope, LOW): the window spans one record write, was there before the diff, and `launch`'s comment explains why reordering the two writes only moves it.
- The orch's start shares the fault (part of a code-scope finding): the lens did not check how `lym beam start` treats a standing orch strand, and nothing read here shows a second orch or an unnoticed one.
- The step waits while no orch can take the line, or while the dobby's scheduling is held: the entry asks that the dobby says so, a retry on each probe tick follows, and the holds are those of the other scheduled steps.
- `runtime.Goexit` is no true kill (focus entry): it frees the lock through the deferred release, as the operating system does at a death, and nothing after it runs. The test fails if the mark is not set or not cleared, or if the lock is not held.
- An attach that clears the mark has no test (focus entry): none of the listed roles is attached, so a break there ends no agent at work.
- The moved functions `sendStartPrompt`, `noticeStartPromptHeld` and `postRefusedReexec` are unrequested scope: the file length cap forces the moves, and their code is unchanged.

```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the board entry's goal points and back (lens code-scope).

**Decisions.** The record holds only `## Goal`, with no `Added after Discussion` entries.
- **G1 (Expected):** a start cut off between the opened session and the sent task leaves nothing that looks like an agent at work. Either the start finishes by itself, or the dobby finds the session, ends it and says so.
- **G2 (Check):** other starts that open a session first and send its task after may share the fault. Fix it in the shared start where they do.

**Changes and the decision each traces to**

| # | Change | Traces to |
|---|---|---|
| 1 | Start lock, `StartPending` mark, `recordStartFinished` (`run.go`, `rundir.go`, shuttle `cutoffstart.go`) | G1, G2 |
| 2 | `Runner.CutOffStarts`, `readCutOffStart` | G1, G2 |
| 3 | An attach clears the mark (`attach.go`) | forced by 1 |
| 4 | `cutOffStartStep`, the role list, the line, the `tick` call and `Deps.CutOffStarts` | G1 ("the dobby finds … ends it and says so"); role list G2 |
| 5 | Wiring in `beamcli` (`dobbyagents.go`, `dobbydeps.go`) | forced by 4 |
| 6 | Both `doc.go` sections | forced by 1, 2 and 4 |
| 7 | `sendStartPrompt` and `noticeStartPromptHeld` moved to `startprompt.go`; `run.go` ratchet entry lowered | forced by 1 (`PATTERN-file-length`: a listed file may only shrink). Code is unchanged; one comment sentence is split in two |
| 8 | `postRefusedReexec` moved to `reexechold.go` | forced by 4 (the commit message names the 1000-line cap on `loop.go`) |
| 9 | Cut-off test and the harness's `runner` field | forced by 1 and 4 |

No change is unrequested scope.

**Decisions and the changes that build them**
- **G1:** 1, 2, 4. Built for the intake agent, apart from finding 4.
- **G2:** 1, 2 and the role list in 4. Built in part; see findings 1 to 3.

**Findings**

1. **MEDIUM, scope: `internal/dobbyengine/cutoffstart.go:23-25`. The role list omits the relay's answerer.**
   - The answerer matches the list's own criterion: a cold agent in a dobby's worktree that no other process resumes.
   - It launches in the dobby's worktree through the same `runnerAgentShuttle` (`internal/beamcli/dobbyrelay.go`, `relayAnswererDeps`), so through the shared `Runner.StartGated`.
   - `startAnswerer` writes its relay entry only after `Shuttle.Start` returns (`internal/relayengine/answerer.go:308` onward). A dobby killed mid-start leaves an idle answerer that no record names.
   - Its record is marked pending, but the step never asks for role `AnswererRole` (`answerer.go:35`).
   - Fix: include the role. `relayengine` appears to import `dobbyengine`, so use `agentname.RoleAnswerer`, which `AnswererRole` equals.

2. **MEDIUM, scope: `internal/beamcli/dobbydeps.go:595`. A describer cut off in a root-driven beam's worktree is never looked for.**
   - `CutOffStarts` is wired over the dobby's own worktree only.
   - `drivenDescriber` starts the describer over the driven beam's worktree (`internal/beamcli/dobbyagents.go`), and that beam runs no dobby.
   - `BeamDescribeRole` is in the role list, so the role is meant to be covered.
   - `landing/summary.md` states this as a limit. The answer key does not license it.
   - Fix: also look in the worktrees of the driven beams.

3. **MEDIUM, scope: `internal/dobbyengine/cutoffstart.go:23`. The unawaited sessions share the fault and nothing covers them.**
   - The sampler session (`internal/loomshed/samplersession.go:273`), the PR-Review session (`internal/landingshed/prsession.go:83`) and the orch (`internal/orchcli/start.go:887`) all go through `StartSession`, so through the same `launch`.
   - The sampler and PR-Review rows record the strand only after `StartSession` returns. After a kill, their re-entry finds no strand and starts a second session beside the idle one.
   - `landing/summary.md` leaves out run-step agents and the orch because a later step attaches to the run. That does not hold here: `attach.go` (`dispositionCandidate`) says an unawaited run "is never attached".
   - Not checked: whether some other path later reaps these strands, and how `lym beam start` treats an existing orch strand.
   - Fix: have the starter's re-entry end a cut-off start of its own role, through `Runner.CutOffStarts`.

4. **LOW, scope: `internal/shuttleengine/run.go:711-753`. A kill between `AddStrand` and the first `saveRunState` still leaves a session that nothing finds.**
   - No `run.json` exists yet, so `CutOffStarts` skips the directory. This is inside G1's interval, between the opened session and the sent task.
   - The window existed before the diff, spans about one file write, and is documented in the code comment there and in `landing/summary.md`. That is why it is LOW.

**Tool calls (1)**
- Read `relayengine/answerer.go` (role, spec, start), `samplersession.go` and `prsession.go` (`ensureSession`) and `orchcli/start.go` (`launchOrch`). My context held only grep lines for these starters, not when each records its strand.

No throwaway repository was created.

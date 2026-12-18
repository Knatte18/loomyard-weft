---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-child-processes.md:34
    summary: The Run process owner rule names the only runproc functions that may end or signal a run's processes, and SuspendRole, which orchcli's endDobby now signals through, is not among them.
    fix: "In pattern/PATTERN-child-processes.md under `## Run process owner`, add `SuspendRole` to each list of allowed ends: the `Rule:` line (line 34), the body sentence after it (line 37), the bullet that opens with `End`, `EndSparing`, `EndRole`, `EndRecord` and `EndSubject` end the processes an owner holds (line 45), and the `### Enforcement` review bullet (line 64). In that bullet list, add one sentence saying that `SuspendRole` ends like `EndRole` and its end notices mark the end as one the ended runs' next driver resumes. PATTERN.md's one-line entry for PATTERN-child-processes names no function list, so it needs no edit."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/driverules.go:305
    summary: A resume stop shares the interrupted re-step cap and its per-stop-key count, so a third beam stop during one row, or a beam stop after an earlier interrupted re-step at the same key, hands the run back halted. The Goal asks for the run to resume as if the stop were a pause.
    fix: "In decideDrive (internal/sheddriver/driverules.go:305-307), stop counting a resume stop against driveRepairCap: make the `stop.ResumeStop` case re-step unconditionally, and drop the second `stop.ResumeStop` hand-back row. A re-step for a resume stop must not consume the interrupted rows' budget either. RepairCount counts every SettleRestep record at the stop key (repairCount, driverules.go:270), so record the resume re-step under a settle action of its own, or skip it in repairCount, so that a later plain interrupted stop at the same key keeps its full cap. Before choosing, read the shedrun settle-action constants. Unverified: whether adding a settle action needs a change to readers of the settle records outside sheddriver. Update the doc.go rule bullet (internal/sheddriver/doc.go:35-36) to match. In TestDecideDrive (driverules_test.go), replace the row \"a stop lym ended for the next driver hands back once its re-steps ran out\" with a row asserting a re-step at RepairCount driveRepairCap. That replaced row loosens an assertion only this diff added, so no Loosened-Check trailer applies."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-status-spec.md:155
    summary: The loop envelope key spec has no section for the new resume_stop key. Its deliberate_stop section still says the key is set whenever the loop log marks a lym end as the signal's sender, which a resumable lym end now contradicts.
    fix: "In contracts/specs/loom-status-spec.md, narrow the second sentence of `## The deliberate_stop key` to a lym end that does not leave the run to its next driver. After that section, add `## The resume_stop key`. Say there that the loop's stop envelope carries `loop.resume_stop`, set to true, only when the loop log marks a lym end of the run's processes that leaves the run to its next driver, and that `lym loom status` carries no such key. Add that the key never appears with `deliberate_stop`, that a busy stop never carries it, and that the run is still written failed and the Go driver re-steps it."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/orchcli/cli.go:397
    summary: No test fails if BeamDown's dobby end goes back to runproc.EndRole. The fix's one load-bearing line is wired only in wireCLI, and orchcli's beamdown_test replaces endDobby with a seam.
    fix: "Add a test that drives the real wired endDobby: build an orchCLI through wireCLI for a beam worktree of a hubforge fixture. Register a live child process under the beam's owner with runproc role RoleDobby and a process below it, call endDobby, and assert that the end notice runproc.ReadOwnEndNotice reads for the process below carries Resumes true. Pick the lowest tier that can spawn and register a real process, as the existing runproc-registering integration tests do, for example internal/battencli/wire_seams_test.go. Unverified: whether wireCLI can be reached from an orchcli test with a hubforge hub and no reed session, since I did not read wireCLI's earlier wiring (internal/orchcli/cli.go:258-384). If it cannot, extract the endDobby closure's construction into a small function of runProcDir and owner, and test that function instead."
  - id: F5
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:40
    summary: The change description admits that a run whose dead loop was reported failed before the next dobby's pass stays halted. The Goal, that a run a beam stop ended is resumed by the next dobby, names no such exception.
    fix: "Two choices for the run's parent. (a) Accept the gap: keep the code, and the summary's last Design decisions bullet stays as the record of it. (b) Build the missing path: have the next dobby's pass pick up a run whose status is failed with a ResumeStopCause error and re-step it as the driver's resume_stop row does. Unverified: which call reports a dead loop before a dobby pass, and so how reachable the gap is. I did not trace the callers of RunUntilStop outside the driver."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/orchcli/stop.go:42
    summary: BeamDown's new comments, the commit message and the summary all say the dobby's end leaves runs to the next dobby, and that cancel and teardown still end deliberately. But batten cancel's StopBeam and the pawl Beam-Down step also call BeamDown, and they reach SuspendRole with no next dobby.
    fix: "Qualify the claims, keeping the code. In internal/orchcli/stop.go:42 and the endDobby field comment at internal/orchcli/cli.go:138, say the dobby's end marks the loops below it for resumption by the worktree's next dobby, should one start. In _lym/landing/summary.md's first Design decisions bullet, replace the claim that only BeamDown's dobby end uses SuspendRole and that cancel and teardown keep their notices without resumes. Say instead that batten cancel's beam stop and the pawl Beam-Down step reach SuspendRole through BeamDown, after the cancel has ended its runs and after the pawl run found no work left under the beam."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/orchcli/doc.go:127
    summary: The added line says BeamDown ends the dobby through runproc.SuspendRole, but the unchanged next line still says each end goes through runproc.EndRole.
    fix: "Reword internal/orchcli/doc.go:127 to say: each end is role-scoped, the dobby's through `runproc.SuspendRole` and the orch process's through `runproc.EndRole`, so no other process of the beam is signalled. Merge it with line 126 so the dobby's function is named once."
---

### [BLOCKING] The child-processes rule does not list SuspendRole

**Location:** pattern/PATTERN-child-processes.md:34

**Issue:** The rule says a run's processes are ended or signalled only through `End`, `EndSparing`, `EndRole`, `EndRecord`, `EndSubject` or `QuitRecord`, and that any other route is a review finding.
`internal/orchcli/cli.go:398` now ends the dobby, and the loops below it, through `runproc.SuspendRole`.
The diff updated `internal/runproc/doc.go`'s list but not the rule's background, so by the rule's own text the new call site breaks the constraint.

### [MEDIUM] A resume stop uses up the interrupted re-step cap

**Location:** internal/sheddriver/driverules.go:305

**Issue:** `repairCount` counts every restep settle record at a stop key: producer, history length and state.
A resumed row that is beam-stopped again before it appends a history entry keeps that key.
Only the pawl recipe wires `CompletedWake`, which resets the count.
So the third beam stop and start during one long row hands the run back, failed, with the same hand-run way forward the Seen section complains of.
The commit and the summary present the shared cap as a choice, but the Goal's "as if the stop had been a pause" sets no limit.
The cap guards against loops that keep crashing, not against operator stops.
The code-scope lens raised the same defect as a scope gap; it is merged here.

### [MEDIUM] The status spec lacks the resume_stop key and misdescribes deliberate_stop

**Location:** contracts/specs/loom-status-spec.md:155

**Issue:** The spec gives a section to every loop envelope key a driver reads: `hand_back`, `restep_hold` and `deliberate_stop`.
The diff adds `loop.resume_stop` (`internal/shedverbs/loopenvelope.go`) and the Go driver parses it, but the spec has no section for it.
The `deliberate_stop` section still says the key is set when the loop log marks any lym end as the sender, which a resumable end no longer does.

### [MEDIUM] No test pins the beam stop's resumable end

**Location:** internal/orchcli/cli.go:397

**Issue:** The fix rests on one line, `endDobby` calling `SuspendRole` instead of `EndRole`.
`internal/orchcli/beamdown_test.go` stubs `endDobby`, and the runproc row tests `ender.resumes` directly, so reverting that line fails no test.
This is the behaviour the task fixes, and its break is the bug seen.

### [LOW] A run already reported failed stays halted

**Location:** _lym/landing/summary.md:40

**Issue:** The summary's last Design decisions bullet says a run whose dead loop was reported, with its status written failed, before the next dobby started gets no pass and stays halted.
The Goal makes no such exception.
How reachable the gap is depends on what reports a dead loop outside a dobby pass, which this round did not trace, so the call is the parent's.

### [LOW] BeamDown's resume claims do not fit its cancel and teardown callers

**Location:** internal/orchcli/stop.go:42

**Issue:** `BeamDown` is also called by batten cancel's `StopBeam` (`internal/battencli/cancelcmd.go:453`) and the pawl Beam-Down seam (`internal/loomcli/pawlwiring.go:226`).
Both now end the dobby through `SuspendRole`, though no next dobby follows.
In practice the cancel has already ended its runs through `EndForCancel` (`internal/battencli/cancel.go:410`), and the pawl run checks `WorkRemains` first, so few loops, if any, remain below the dobby.
Still, the commit message's "A cancel, a teardown or a hand-over still ends a loop deliberately" and the summary's list of ends that keep their notices without `resumes` do not hold for these two paths.

### [LOW] orchcli's package doc contradicts itself on the end function

**Location:** internal/orchcli/doc.go:127

**Issue:** Line 126 now says the dobby ends through `runproc.SuspendRole`, and line 127 still says each end goes through `runproc.EndRole`.

## Rejected

- Root-drive suspending the beam's dobby (`internal/beamcli/rootdrive.go:105`): it hands the beam's tasks to the prime's dobby on the same machine. The Goal leaves only a cancel or a hand-over to another machine halted, so resuming there is what it asks for.
- A dying run driver re-stepping a resume stop before it exits, which could start a loop outside the end's process reading: no driver path installs a SIGTERM handler (signal handling sits only in the loop process, `internal/shedverbs/loop.go:621`), so a pass process below the dobby ends on the signal before it can act on an envelope.
- The two-way door: the `resumes` notice key and the `resume_stop` envelope key are additive, older binaries ignore them, and the summary names how an older driver reads the new stop. Reverting leaves no record unreadable.
- The prompt-driven driver stencils listing no `resume_stop`: a prompt-driven run keeps the loop's own re-step, and no beam-stop path in the diff hands such a stop to a prompt-driven driver.

## Focus departures

- "Test reach: does any test fail if BeamDown goes back to EndRole, or if a cancel or hand-over path suspends? Were the integration-tier tests touched by the EndedBy signature change run?" On the second question: the rubric's `## Changed tests left unrun` reads `none`, and I ran no gate call myself, since gate calls are outside a reviewer's write-free step. I relied on that section instead of verifying which tier ran `loop_integration_test.go`.

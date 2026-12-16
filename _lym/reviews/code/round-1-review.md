---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/piecer.go:669
    summary: "PiecerRun refuses a live piecer its own run while an ended piecer's unsettled entry still carries the same strand name, because two matches read as none."
    fix: "In PiecerRun, walk current.Piecers from the end and take the last entry whose Strand equals strand; return its Slug and true when its OwedLine is empty, and not found otherwise or with no match. This is sound because reed gives a name to one tracked strand at a time, startPiecer appends each entry, and dropPiecer keeps the order, so the last entry is the latest holder of the name. Reword the doc comment, which says more than one match finds nothing, to say that the latest entry of the name decides, since an ended piecer's entry can outlive its strand. In _lym/landing/summary.md, change the sentence saying that a name more than one entry carries finds nothing, and the design decision on the owed line, to match. Cover it in the existing TestPauseAndResume_ApplyTheCallerRules in internal/tendercli/cli_test.go, with no new test: put {Slug: memberSlug, Key: \"stall-0\", Strand: piecer} first in the recorded Piecers, ahead of the stall-1 entry. The existing refusal of memberSlug and the existing hold, revive and resume of pairSlug then pin the rule. Unverified, since this review changed no file: that the test fails on the present code with that entry added."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: docs/overview.md:1190
    summary: "The tender entry of docs/overview.md states who may pause, resume or revive, and still gives a piecer no reach but an agent's own pair."
    fix: "After the line 'An agent may pause, resume or revive only its own pair; the orchestrator and an external caller may do each for the hub or any pair.', add one line: 'A piecer may pause, hold, resume or revive only the run it was started for, which the check reads from the state record of the dobby that started it.'"
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/tendercli/cli.go:96
    summary: "A refused piecer still falls through to the sandbox check, so a beam dobby's piecer reaches every pair, and the whole hub, of a sandbox hub, against the goal's 'and no other'."
    fix: "In refuseCaller, return refusal before the sandbox call when c.piecer is true. The sandbox check then never runs for a piecer, so the closure that stores piecerRun's error in readErr has no use: pass piecerRun straight to refuseOutsideOwnReach, and word the two comments about a failed 'reach read' as the failed chain read again. In refuseCaller's doc comment, and at the sandbox exception in internal/tendercli/doc.go ('The exception is a run session of another hub that owns this hub as a sandbox'), say that the exception does not cover a piecer. In _lym/landing/summary.md, say that a piecer gets no sandbox reach. The sandbox part of TestPauseAndResume_ApplyTheCallerRules runs as a worker strand, so it is unaffected; add no test."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/tendercli/doc.go:24
    summary: "The package doc says a call outside the caller's reach is refused with the way forward of asking its parent session, but a piecer's refusal names writing an escalate verdict."
    fix: "After the sentence 'A hub-wide call, or one naming another slug, is refused with the way forward of asking its parent session.', add: 'A piecer's refusal names writing an escalate verdict instead, which hands its stop on to the orch.' The later sentence on a failed beam-chain read is right once F3 is applied; if F3 is not applied, word it to cover a failed read of the piecer's record too."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The change description calls the door two-way, but the diff adds a key to the dobby's state record that a separate lym process, which may be another build, now reads to decide a piecer's reach."
    fix: "In the '## Merge danger' section, change the line '**Door:** two-way' to '**Door:** one-way', since the loom-final-summary spec makes the door one-way for a record format another binary reads. Leave the blast radius line as it is."
---

The diff makes the change the board entry asks for.
A piecer's run comes from its dobby's state record, keyed by the strand name reed gave it, and the slug in the call is only compared with that run.
The orch, beam orch, external and plain agent branches are unchanged.
No finding blocks.

I changed no file and ran no test; `go vet` over `internal/tendercli`, `internal/dobbyengine`, `internal/hubgeom` and `internal/beamcli` printed nothing.

### [MEDIUM] A reused strand name makes a live piecer lose its run

**Location:** `internal/dobbyengine/piecer.go:669`, `PiecerRun`
**Issue:** `PiecerRun` finds nothing when more than one entry with no owed line carries the name.
An ended piecer's entry outlives its strand, so this state is reachable:

1. Piecer A, `ly:piecer`, writes a verdict that does not read. Its output file exists, so shuttle ends the run as done and removes the strand (`internal/shuttleengine/wait.go:2083`), which frees the name.
2. A's entry stays, with no owed line, until its deadline (`internal/dobbyengine/piecer.go:448`), ten minutes by default.
3. A stop of another run starts piecer B, and `strandNameLocked` gives it the free name `ly:piecer` (`internal/reedengine/strand.go:251`).
4. B's hold or revive finds two entries and is refused, and B hands its stop to the orch, which is the fault this change is meant to remove.

A piecer whose session died reaches the same state, since its name is freed or reclaimed while its entry waits for the deadline.
A readable verdict leaves a window of one tick, because the dobby offers new stops before it settles old piecers (`internal/dobbyengine/loop.go:878-880`).
The refusal never widens a piecer's reach.

### [MEDIUM] The overview's tender caller rules leave the piecer out

**Location:** `docs/overview.md:1190`
**Issue:** The tender entry lists the reach of an agent, the orch, an external caller, a beam's orch and a sandbox owner's run.
By that list a piecer is an agent that reaches only its own pair, which `internal/tendercli/cli.go:116-124` no longer does.
The same file's piecer section, at line 2529, names `lym tender revive` and `lym tender pause --hold` as piecer verbs, so the two passages disagree.

### [LOW] A piecer keeps the sandbox reach over other runs

**Location:** `internal/tendercli/cli.go:96`
**Issue:** `refuseCaller` asks the sandbox check after any refusal.
`sandboxhub.Permits` accepts every strand name that carries a slug and whose hub lists the target hub, so `ly:<beam>:piecer` passes for any pair there or the whole hub.
A prime's piecer carries no slug and is refused.
The reach is older than this diff and no prompt sends a piecer there, but the goal says "and no other".

### [LOW] The package doc names the wrong way forward for a piecer

**Location:** `internal/tendercli/doc.go:24`
**Issue:** The "Callers" section says a hub-wide call, or one naming another slug, is refused with the way forward of asking the parent session.
For a piecer the refusal at `internal/tendercli/cli.go:124` names writing an escalate verdict.

### [LOW] The door is called two-way over a record format another process reads

**Location:** `_lym/landing/summary.md`, `## Merge danger`
**Issue:** The diff adds the `strand` key to `PiecerState` in the dobby's `state.json`.
`lym tender` now reads that key in a process of its own, beside a long-lived dobby that may still run an older build and write entries without it.
Such a piecer is refused until the dobby runs the new build.
The key is optional and the record is tolerant, so the cost is small, but the spec's one-way list names a record format another binary reads.

## Rejected

- **A piecer can call a tender verb before its entry is written.** `StartNamed` returns once the session is past its startup gates, and one local write follows. The piecer needs a model turn, and its prompt has it read the run's status first. No path was found that reaches a verb inside that window.
- **A piecer inside a tent is still refused.** `HubDeps` refuses every caller in a tent and names the host shell, because no reed engine can be built there. That holds for all callers and is not the reach check the board entry asks to change.
- **The blast radius `tender` leaves out the dobby.** A failed piecer start falls back to the orch as before, while a wrong caller check reaches every pause and resume, so `tender` names the larger break.
- **No test drives a numbered accepting piecer, a beam dobby's record or a failed record read.** Each is a single case of logic the existing tests already reach, and the rubric does not count a missing single case as a finding.
- **A failed read of the state record could widen a piecer's reach.** A read error refuses the call and names its cause, and a record that does not decode reads as absent, which finds no run.

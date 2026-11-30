---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:80
    summary: "D5's wait-by-design rule exempts halts the orch must settle. The only producer that returns Awaiting is the Bouncer escalation (internal/shedadapters/bouncer.go:1721), so an awaiting stop that is no review or budget escalation is an escalation the arbiter does not admit: a cause that goes to the run's parent, an unreadable escalation, or any batten-driven run, whose seam always answers false (internal/arbiterstop/arbiterstop.go:112-122, internal/battencli/drive.go:400-403). decideDrive relays its parent notice and hands back (internal/sheddriver/driverules.go:299-300), classOf gives it the empty class (internal/sheddriver/stopidentity.go:58-59), and recordHalt stamps nothing (stopidentity.go:255-256). The orch must rule on that round with a circling verb, yet neither D5 nor the existing chase ever chases it, so it is the silent stall the Goal forbids, and the rationale line 99 (none is a halt the orch settles) is false. The same path takes D3's fallback hand-back, since handOver's unreadable-build and record-failure branches retrack the stop with classOf over empty facts, which reads an awaiting escalation as the empty class."
    fix: "In D5 of _lym/discussion/decision-record.md, delete the wait-by-design paragraph (lines 80-82) and the sentence of line 99 that keeps relay stops out of the chase. State instead that an unstamped awaiting stop the drive relayed and handed back is D5's, whatever the reason its class is empty, and that D9's action for it is to rule on the escalation as its relay notice says, with a circling verb, `lym loom resume` or a `goto`. Keep the restep, network-failure and no-stop-record cases as D5's. In the declared-wait list (lines 84-91), state for each wait the run state it counts in: a wait-reminder row (PR-Review, Sampler-Session) counts only while the run is running at that row, never for a halt there, and the plan-ahead `parked` mark, the raddle split approval, Beam-Await and runfsm's Parked state count in the state each one waits in. Unverified: whether a pawl run waiting at Beam-Await is running or halted (internal/beamcli/land.go:408-409 says Beam-Await halts by an error stop); the plan writer reads it from internal/pawlengine. In AC D5 (line 321), replace the row `a planned awaiting relay stop tracked under the empty class is not chased` with two rows: an awaiting escalation the arbiter refuses, relayed and handed back with no stamp, is chased; and a hand-back after D3's hand-over failed on an unreadable on-disk build is chased."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:148
    summary: "D9's cover can silence a severe-kind stall for good. A later stall at a key a severe chase covers is recorded as covered and never chased, and the key stays until the stop key or row moves on (line 153). Counterexample: a D7 gate stall is chased at row R; while it stands, the driver dies past its respawn cap at R, or an agent asks a creel question; that stall is covered; the gate hold then ends with the dead holder before D7's severe interval, so D7 is never posted; a capped driver makes no progress, so the row never moves, and the driver or question stall is never chased or posted, under full too. The same happens to a question opened under a standing D4 chase at a halted stop key. This breaks the Goal, the rationale's one severe post per stall, and role-autonomy.md:104's promise that lym posts an unanswered question as severe. Line 149's rule covers only stalls that open after the chased stall ended."
    fix: "In D9 of _lym/discussion/decision-record.md (lines 148-153), state that a stall covered by a severe chase stays covered only while the covering stall stands. Once the covering stall ends, a covered stall of a severe kind that still stands is chased from that moment on its own kind's interval, and under full it is posted as severe one `beam.halt_chase_min` interval after that chase. A covered stall of a slow kind stays covered. State that the chased keys follow the stalls' own rules on a pause and on a level that reads off: kept through a pause as holdSevere keeps the stalls (internal/dobbyengine/severe.go:280-297), and dropped with the memory when the level reads off (severe.go:193-194). Add to the D1, D9 acceptance bullet (lines 329-333) the row: a D7 chase at a row, a question stall opened under it, the D7 stall ends, and the question is then chased and, under full, posted as severe."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:254
    summary: "Outsider text still reaches a started task through a fold, which D15 leaves unbounded since it bounds only writes beyond `lym board intake`. `lym board intake import` with `into` appends the issue body and every comment to any existing entry: foldIssue checks no kind (internal/boardengine/intake.go:278-310), and only a run-held entry refuses it (contracts/orchrole/role-intake.md:40). Under full, an outsider's issue spawns the intake agent with no operator step, and the agent can fold it into a released task that its parent's dobby then starts; D13 checks authors only on bug notes. A fold into a bug note D13 has already mailed reaches D14's promote too, since D13 checks authors once, when it mails the note (line 221). Import is also not bounded to the recorded listing, as close is (line 258). Both paths break the rationales at lines 229 and 262."
    fix: "In D15 of _lym/discussion/decision-record.md (lines 254-258), add that the board guard, keyed on the intake role, refuses from its strand a `lym board intake import` whose `into` names an entry of kind task, naming a new note as the way forward, and an import of an issue outside the listing the intake record keeps, naming that listing. In D13 (lines 213-221), add that the dobby keeps with each mailed note the issue numbers it recorded when mailed, and on each triage pass re-reads a mailed note whose `issues` have grown since: it runs the author check on the added issues and posts a `[dobby triage]` line listing the note again, as left for the operator when an added issue or its comments has another author. In D14 (lines 233-243), add that the orch promotes a note only when its `issues` are the ones the latest `[dobby triage]` line for it names, and otherwise leaves it for that line. Add AC D15 rows (line 351-353): a fold into a task and an import outside the listing are refused from the intake strand. Add an AC D13 row (lines 346-349): a mailed note that later gains an outsider's issue is listed again as left for the operator."
  - id: F4
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:216
    summary: "D13 keeps only the watermark and the set of notes mailed (line 221), so it cannot tell a bug note present when the watermark was set from one labelled bug later. On a first run, or after the state record is lost or the owner machine changes, the watermark is set at the dobby's start and the first triage tick sees every existing bug note for the first time after it, so it mails them all. Under full the orch then starts them as darn light tasks, including notes the operator chose to hold, which line 222 and the support log's rejected alternative (triaging every bug note at first run) rule out and which is the risky start the operator named. Reading the created or revised time instead drops the relabelled note line 216 asks for, or takes any older note someone edits."
    fix: "In D13 of _lym/discussion/decision-record.md (lines 216, 221-222), replace the watermark with a set of seen bug notes kept in the dobby state record. A dobby with no such set seeds it, on its first triage pass, with every bug note the board then holds, and mails none of them. A note is new when it reads as a bug note and is absent from the set; it enters the set when first seen so, which keeps the case of a note labelled `bug` after the seeding. Update the Auto-mode assumption for D13 (line 302) and the Question ledger line in _lym/discussion/support-log.md (line 118) to name the seen set instead of the watermark. In AC D13 (lines 346-349), replace `a dobby with no watermark sets it to its start` with: a dobby with no seen set mails none of the bug notes on the board at its first pass, and a note labelled `bug` after that pass is mailed."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:interactions
    carries: F18
    location: _lym/discussion/decision-record.md:116
    summary: "D7 promises one line per hold, but neither D7 nor D9 states when a D7 stall is chased. The support log's Turn 4 and the existing chaseStall (internal/dobbyengine/severe.go:416-423) put a chase `beam.halt_chase_min` after the stall opens, while the gate-hold notice goes at the bound itself (internal/dobbyengine/gatehold.go:113-118). With no chase line sent at the bound, the notice goes and the chase follows, so one hold sends two lines, and AC D7's `autonomy true gets the chase and no gate-hold notice` cannot be met."
    fix: "In D7 of _lym/discussion/decision-record.md (lines 113-117), state that a gate or verify stall opens at its bound and is chased on the probe tick it opens, with no `beam.halt_chase_min` wait, as D4's is, and that under full it is posted as severe one `beam.halt_chase_min` interval after that chase. Unverified: that severeHalts runs before gateHolds within one tick (internal/dobbyengine/loop.go:766 and :770, as the existing-paths lens read them), which lets the chase line be sent before the notice reads it. In AC D7 (lines 325-327), add the row: a hold past its bound under `true` sends exactly one line, the chase."
  - id: F6
    severity: LOW
    class: design
    origin: lens:bound-breaker
    carries: F13
    location: _lym/discussion/decision-record.md:66
    summary: "D4's grace rests on a false claim: that a driver dying between the arbiter's spawn and the strand's record is respawned by batten and takes the lock inside `driverStartGrace`. The arbiter runs only at a halted stop (internal/sheddriver/driverules.go:297), and batten never respawns a halted child (internal/battenshed/innerrun.go:356, as the bound-breaker lens read it), so nothing takes the lock within the one-minute grace (internal/dobbyengine/runnotice.go:50). The live-strand check is what holds the chase off in that gap."
    fix: "In D4 of _lym/discussion/decision-record.md (lines 66-67), replace `so a driver that dies between the arbiter's spawn and the strand's record, and is respawned by batten, takes the lock inside the grace and holds the stall off` with a sentence saying the grace covers the gap between the arbiter's spawn and the strand's record, in which the live-strand lookup may not yet see the strand. Keep the grace and its AC row. Unverified: internal/battenshed/innerrun.go:356, which this review did not read itself."
prior:
  - id: F1
    status: resolved
    answer: "D5 now tells the driver park marker from the plan-ahead `parked` mark. The wait-by-design exemption the fix added rests on a premise this round disproves, raised as the new F1."
  - id: F2
    status: resolved
    answer: "A slow kind's chase now covers only slow stalls. The cover's lifetime under a severe chase is a new defect, raised as F2."
  - id: F3
    status: resolved
    answer: "D13 reads issue and comment authors through hubissues by the note's issue numbers. The fold path that bypasses D13 is raised as F3."
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
    answer: "D15 states the bound of every board write, and names the stencil as the only bound on creel mail and file edits. The intake verbs left unbounded are raised as F3."
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: open
  - id: F14
    status: resolved
  - id: F15
    status: resolved
    answer: "First sighting, mail on success and the owed send are stated. The state cannot tell a note present at the watermark from one labelled later, raised as F4."
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: open
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
  - id: F22
    status: resolved
  - id: F23
    status: resolved
  - id: F24
    status: resolved
---

# Discussion review, round 2

Four lenses ran: interactions, existing-paths, bound-breaker and walkthrough.
Their reports sit beside this file as `round-2-review.lens-<lens>.md`.
Three defects were found by every lens or by three of them, and are merged below.
F4 was rated MEDIUM by three lenses; it is raised to BLOCKING here because under `full` it makes autonomy start tasks from notes the operator held, which is the risky start the operator named in the board entry.

### [BLOCKING] D5 exempts the escalations the orch must settle

**Location:** `_lym/discussion/decision-record.md:80`

**Issue:** The record treats an awaiting stop with the empty class as a planned wait. The code has no such planned wait: the Bouncer escalation is the only producer that returns Awaiting, and every one the arbiter does not admit is relayed to the orch unstamped.
D5 then never chases it, and neither does the existing chase.
The interactions, existing-paths, bound-breaker and walkthrough lenses each raised this.
The existing-paths lens also traced D3's fallback through `handOver`, which retracks the stop with empty facts and so lands in the same empty class.

### [BLOCKING] D9 keeps a severe stall covered after its cover ends

**Location:** `_lym/discussion/decision-record.md:148`

**Issue:** A stall that opens under a standing severe chase is never chased, even once the covering stall has ended, and its key stays until the row or stop key moves.
A dead driver past its cap never moves the row, so its stall is never chased or posted.
The interactions, bound-breaker and walkthrough lenses raised this, and the existing-paths lens added the pause and level-off lifetime of the chased keys.

### [BLOCKING] An intake fold carries outsider text into a task

**Location:** `_lym/discussion/decision-record.md:254`

**Issue:** D15 bounds every board write except the intake verbs themselves, and `foldIssue` folds into any entry, a released task included.
D13's author check reads only bug notes, once, when it mails them.
An outsider's issue taken in automatically under `full` can therefore reach a task its dobby starts, or a mailed bug note the orch promotes.
The interactions, bound-breaker and walkthrough lenses each raised this.

### [BLOCKING] Triage mails every older bug note on its first pass

**Location:** `_lym/discussion/decision-record.md:216`

**Issue:** The watermark and the mailed set cannot tell a note present at the watermark from a note labelled later.
So the first pass after a fresh state record mails every bug note on the board, against D13's own promise and the support log's rejected alternative.

### [LOW] D7's chase time leaves two lines per hold

**Location:** `_lym/discussion/decision-record.md:116`

**Issue:** This carries F18. The chase now replaces the notice, but with no chase time stated the notice goes at the bound and the chase follows later.

### [LOW] D4's grace rests on a batten respawn that never happens

**Location:** `_lym/discussion/decision-record.md:66`

**Issue:** This carries F13. The grace and the live-strand check were added as asked, but the stated purpose of the grace is wrong, since batten never respawns a halted child.

## Noted below the incremental bar

This round raises new findings only at BLOCKING.
These lens findings hold, but stay below that bar; the fixer may take them while editing the same lines:

- D8 never says when a row's clock starts. A run resumed after a long halt at an unchanged row and history length reads the whole halt as overrun (walkthrough W5).
  Counting from the later of the last change and the start of the current running episode, as the quiet notice does, avoids it.
- D10 never says that `lym board intake start` lists the issues itself, or what it does on an empty listing (walkthrough W7).
- A `[dobby triage]` line the orch drops is never repeated and nothing chases it, so a mailed bug note can wait unseen. That falls short of the Goal's "nothing may stall silently".

## Focus verdicts

- Halt trigger against planned waits: no planned awaiting wait exists, and the exemption hides the parent-bound escalations (F1).
- Running rows that wait by design: PR-Review, Sampler-Session, Beam-Await and the interactive raddle approval are all declared waits that D6 and D8 honour.
  They need to count only in the state each waits in (F1's fix).
- One-chase precedence: it can silence a severe stall for good, and the chased keys outlive the stall that set them (F2).
- Clocks and bounds: the new kinds run on awake time. D7's chase time is unstated (F5) and D4's grace rationale is false (F6). D8's clock start sits below the bar.
- Outsider text to a started task: it gets through by a fold into a task or into a mailed note (F3). Triage under a beam that is not at `full` is closed by D13's per-note lookup.
- Intake agent capabilities: closes are bounded to the listing, and board writes beyond the intake verbs are bounded by the guard. Mail and file edits are bounded by the stencil alone, which D15 states.
  The parent, the directives and engine parity are named in D10 and its acceptance criteria.
- Intake end to end: machine, starter, completion line, timeout and no-report line hold. Triage can still mail older notes on a first pass (F4), and a dropped triage line goes unrepeated (noted above).

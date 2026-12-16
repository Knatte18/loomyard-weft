---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/dobbyengine/runstall.go:194
    origin: "lens:code-correctness"
    summary: "A chased row-overrun stall is chased again every interval, and posted as a knock-off at full, while the run is at work, in a line whose time and bound are missing."
    fix: "In readRunningStalls, in the `case d.atWorkRuns[slug]` branch, also append stallKindOverrun to the named result `unread` when a chased stall is kept, so knockOffRun skips the kind on that tick as it does for a failed read. Extend the branch's comment and the function's doc comment to say that a stall kept while the run is at work is neither chased nor posted. In runstall_test.go, in the AfterWorkUnderWay row of AChasedStallIsNotReopenedUnchased, assert that len(s.orch) is still 1 and s.slack is empty after the 11-minute probe under the interrupt; run the same check at AutonomyFull."
  - id: F2
    severity: BLOCKING
    class: design
    location: internal/dobbyengine/knockoff.go:471
    origin: "lens:code-scope"
    summary: "A stall chased before any pause is never chased or posted again once the pause lifts, though it still stands, which is the told-once hole cause 4 asks to close."
    fix: "In liftStall, clear HeldAt and set LiftedAt to now for every held stall, chased or not. In lastChase, return the latest of ChasedAt, LastChasedAt and LiftedAt, so the next chase comes one interval after the lift. Rewrite the comments of liftStall and lastChase and of StallState.HeldAt and LiftedAt, the doc.go lines that say a chased stall stays held and covers nothing once the pause lifts, and the design decision in _lym/landing/summary.md that defends it. In knockoff_test.go, change AHoldAfterTheChaseGetsNoKnockOffEvenOnceLifted to expect silence under the pause and the repeat an interval after the lift, and change AQuestionCoveredByAVerifyChaseIsChasedFromTheLiftOfAPauseThatHeldBoth, since the verify stall then covers the question again after the lift. Unverified: which other rows rest on the old hold, and that the changed rows still fail when the code they cover is broken."
  - id: F3
    severity: MEDIUM
    class: scope
    location: internal/hibernateengine/wake.go:114
    origin: "lens:code-scope"
    summary: "The wake after a hibernate pauses each run its origin reconcile stopped with no lym reason, so that lym-set pause still holds the stall watch off without end."
    fix: "In holdRuns, add LymReason to the PauseRequest, built as \"the wake's origin reconcile stopped the run: \" + runStep(run), since runStep also words a parked push, which has no way forward of its own. Say in the function's comment that no one chose the pause. Assert the LymReason in the existing watch_test.go case that reads w.pauses for p1; the fake in world_test.go records whole PauseRequest values."
  - id: F4
    severity: MEDIUM
    class: design
    location: internal/dobbyengine/pausestall.go:27
    origin: "lens:code-correctness"
    summary: "A lym pause stall that a hub-wide or other chosen pause once held keeps HeldAt, so it is never chased again although the lym pause still stands alone."
    fix: "In readPauseStall, carry the recorded stall over with `stall = liftStall(recorded[i], now)` instead of `stall = recorded[i]`. With F2's change to liftStall this clears the hold of a chased and an unchased stall alike. Add one row to TestKnockOffs_StallChase: a lym pause, then an hour in which LymReason reads empty, then the lym pause alone again, expecting one chase an interval later."
  - id: F5
    severity: MEDIUM
    class: design
    location: internal/tenderengine/pause.go:171
    origin: "lens:code-correctness"
    summary: "A plain pause the operator or the orch sets over a live lym entry leaves its lym reason in place, so a pause someone chose is still chased."
    fix: "In the loop over record.Live in Pause, when the scope already has an entry and req.LymReason is empty, set record.Live[i].LymReason to the empty string before the entry is returned. Update the LymReason comment of PauseRequest, which says such an entry is kept as it stands. Extend TestPausePair_PausesTheSlugOnceUnderTheDefaultCaller or an existing Pause test with a plain pause over a lym entry."
  - id: F6
    severity: MEDIUM
    class: scope
    location: internal/dobbyengine/runnotice.go:216
    origin: "lens:code-scope"
    summary: "The run notices still skip the child of a run whose batten status is paused, while the Goal asks for every run whose batten status is not running."
    fix: "Admit runStatePaused beside haltedState in the condition of runNotices, and reword its doc comment and the first bullet of the run notices in doc.go. noticeCondition already returns no condition while a pause covers the run, and nudgeTakesIdle and noteHalt are already limited to a running batten state. In runnotice_test.go, replace ARunWhoseBattenStateIsPausedSendsNothing with a row that expects the dead-driver notice of a paused batten run no pause covers."
  - id: F7
    severity: MEDIUM
    class: consistency
    location: internal/dobbyengine/template.yaml:19
    origin: "lens:code-affected-set"
    summary: "The shipped text of beam.halt_chase_min still says the dobby chases the orch once, never posts an idle or overrun run, and posts a stall one interval after its chase."
    fix: "Reword the comment of halt_chase_min: a stall is chased after this many minutes and again after each further interval while it stands, unless the orch set a wait with `lym beam chase-wait`; under full, a stall of any kind still standing this many minutes after its second chase is posted as a knock-off. Drop \"once\" and \"and never posted\". Bring the HaltChaseMin comment in config.go and the haltChaseMinKey comment in keynames.go in line."
  - id: F8
    severity: MEDIUM
    class: scope
    location: contracts/stencils/autonomy/autonomy-kind-chase.md:1
    origin: "lens:code-affected-set"
    summary: "The instruction the autonomy module forwards with every chase names neither the wait verb nor the lym pause stall, and its closing rules still assume one chase."
    fix: "In autonomy-kind-chase.md, add a pause lym set on its own to the list of stalls, and say that a stall waiting on something with a known end is answered with `lym beam chase-wait <slug> '<stall-key>' --until <time>`. In autonomy-chase-posted.md, say the stall is posted after its second chase. In autonomy-chase-relayed.md, say that a stall already relayed is not relayed again when its chase repeats. Unverified: whether a test asserts the text of these stencils."
  - id: F9
    severity: MEDIUM
    class: design
    location: contracts/orchrole/role-chases.md:23
    origin: "lens:code-correctness"
    summary: "A gate stall's key holds a pipe character, so the wait command typed as the prompt and the help show it is split by the shell and records no wait."
    fix: "Put the stall key in single quotes in the command in role-chases.md and say why, and do the same in the Long help and its example in internal/beamcli/chasewait.go. The key itself stays `gate-<pid>|<nanoseconds>`, since gatehold.go matches it through gateStallKey."
  - id: F10
    severity: MEDIUM
    class: design
    location: internal/dobbyengine/knockoff.go:428
    origin: "lens:code-correctness"
    summary: "A wait on one stall silences other stalls at its place too, so an agent's question stays unchased for as long as the orch's wait on a verify stands."
    fix: "Pass the run's waits to coverStall, and let a stall whose wait stands, read with chaseWaitStands, cover only a stall for which slowKind is true. Update coverStall's comment and the cover bullet in doc.go. Add a case to TestKnockOffs_ChaseWait: a chased verify with a wait on it and a question at the same row, expecting the question's chase."
  - id: F11
    severity: MEDIUM
    class: consistency
    location: internal/dobbyengine/runstall_test.go:71
    origin: handler
    summary: "The tests that counted every orch line now count first chases alone, with no Loosened-Check trailer, so a repeat that should not go passes them; the at-work row passes despite F1."
    fix: "Keep firstChaseKeys where a row expects repeats, and beside it assert the exact len(s.orch) in the rows of TestKnockOffs_ChasePrecedence, TestKnockOffs_GateAndVerifyStalls, TestKnockOffs_IdleStall and TestKnockOffs_RowOverrunStall that now use firstChaseKeys or requireChases, taking each count from the row's own probe times. Unverified: the exact count per row, and that each still fails when the code it covers is broken."
  - id: F12
    severity: LOW
    class: design
    location: contracts/orchrole/role-chases.md:25
    origin: "lens:code-correctness"
    summary: "When a wait set after the second chase ends, the knock-off post goes on the same tick as the next chase, while the prompt and the help tell the orch only of a chase."
    fix: "In role-chases.md and in the Long help of internal/beamcli/chasewait.go, add that under full autonomy a stall already chased twice is also posted as a knock-off on the first tick after its wait ends, so the orch sets a new wait before then when it needs longer."
  - id: F13
    severity: LOW
    class: consistency
    location: internal/dobbyengine/chaseline.go:85
    origin: handler
    summary: "The chase of a lym pause over a halted batten run names only the pause verbs, though the summary and doc.go say every chase of a batten run's own stop names its batten verbs."
    fix: "In the stallKindPause case of chaseLine, when stop.battenRun is set, append \"; the batten run then goes on with `lym batten run` or `lym batten goto` from the prime\" to the way forward. In doc.go and _lym/landing/summary.md, except a question stall from the claim that every line names the batten verbs, since a question is answered through creel."
  - id: F14
    severity: LOW
    class: design
    location: internal/dobbyengine/chaseline.go:127
    origin: "lens:code-correctness"
    summary: "The knock-off post of an agent's open question on a halted batten run asks the operator how to settle the batten run instead of the question."
    fix: "Give postWay the stall's kind, and return postWayForward for stallKindQuestion whatever the stop is. Pass stallKindHalt from knockOffHaltLine and stall.Kind from stallPostLine."
  - id: F15
    severity: LOW
    class: scope
    location: internal/dobbyengine/doc.go:985
    origin: "lens:code-scope"
    summary: "Commit a63ba6b27 deletes the package doc's desktop-launcher section, which describes live behaviour this task does not touch, only to fit the file length cap."
    fix: "Restore the section's heading and three bullets before the section on the view, and take the room from the stall-chase section this diff grew. The file holds 999 lines and the section needs 6, so at least 5 lines go. Candidates read: the bullet that only says either stall counts in awake time and the one that says the same of a running child's stalls can become one, and the bullet on a batten run's own stop can join the halt bullet that already names `lym batten run`."
  - id: F16
    severity: LOW
    class: design
    location: internal/beamcli/chasewait.go:78
    origin: "lens:code-correctness"
    summary: "Every DobbyGeometry error is skipped in silence, so an anchor that does not read is reported as no dobby having chased the stall."
    fix: "Collect each DobbyGeometry error in a slice in place of the bare continue, and when no dobby took the wait, join the collected errors into the returned refusal with errors.Join, so the refusal names the worktree that did not read. An absent worktree gives an untyped error, so it is listed too."
  - id: F17
    severity: LOW
    class: design
    location: internal/dobbyengine/pausestall.go:31
    origin: "lens:code-correctness"
    summary: "The pause's reason is cut at 200 characters, and its way forward comes last in the pre-push check's text, so the chase can drop the very step it asks for."
    fix: "Cut the reason at a constant of its own in pausestall.go, such as `const pauseReasonMax = 600`, in place of runNoticeErrorMax, with a comment saying the reason ends in its way forward."
  - id: F18
    severity: LOW
    class: consistency
    location: docs/research/stall-watch-holes.md:8
    origin: "lens:code-affected-set"
    summary: "The study's outcome names no landing commit or slug for the three fixed causes, which the research index requires of each item."
    fix: "In the outcome of the preamble, write that causes 2, 3 and 4 are fixed by `stall-watch-fixes`, and add the same slug to the study's entry in docs/research/README.md."
  - id: F19
    severity: NIT
    class: consistency
    location: internal/dobbyengine/chaseline.go:166
    origin: "lens:code-correctness"
    summary: "The idle and pause posts pair a start time with a length counted from when the stall opened, so a post reads idle since a time for fewer minutes than that time gives."
    fix: "In stallPostLine, word the length as the stall's own for stallKindIdle and stallKindPause, as in \"stalled for %d minutes\" after the detail, and update the expected post in TestKnockOffs_IdleStall."
  - id: F20
    severity: NIT
    class: consistency
    location: internal/beamcli/cli.go:41
    origin: "lens:code-affected-set"
    summary: "The beam group's help says where each verb runs from and leaves out chase-wait."
    fix: "Add chase-wait to the verbs the last sentence of the beam command's Long text says run from anywhere in the hub, and change the verb's own help, which says the prime or a beam, to agree; runVerb resolves the prime from any worktree."
---

The chase lines for a halted batten run, the lym reason on the push check's pause and the wait verb do what the Goal asks.
Two defects block.
A run that is at work again after its chase keeps being chased and is posted to the operator,
and a chased stall goes silent for good after any pause.

I read the code and ran no tests.

### [BLOCKING] A run at work is chased again and posted

**Location:** internal/dobbyengine/runstall.go:194

**Issue:** The at-work branch keeps a chased row-overrun stall without naming its kind as unread, so `knockOffRun` passes it to `chaseStall`.
Before this diff a chased slow stall stopped there.
Now `chaseAgain` sends a line each interval and `postStall` posts a knock-off at `full`.
The kept stall carries no detail, so the line reads `running at Darn-Write ; way forward: …`.
This follows directly from a chase that worked: the agent resumes the same row and the chases go on.

### [BLOCKING] A chased stall is silent for good after a pause

**Location:** internal/dobbyengine/knockoff.go:471

**Issue:** `liftStall` clears the hold only of a stall not yet chased, and `chaseStall` returns on a held one.
A halt that is chased, paused and resumed while it still stands gets no further chase and no post.
The Goal says a stall that still stands is chased again after each further interval, and it keeps a hold quiet only while it is one.
The summary's reason, that the hold answers the chase, cannot apply to a pause lym set or a hub-wide one.

### [MEDIUM] The wake's own pause carries no reason

**Location:** internal/hibernateengine/wake.go:114

**Issue:** `holdRuns` pauses each run the wake's reconcile stopped, and the entry outlives the request.
No one chose it, yet `CoverageOf` reads it as chosen.
The Goal's first bullet under cause 2 covers any pause lym sets itself.

### [MEDIUM] A lym pause stall stays held after another pause lifts

**Location:** internal/dobbyengine/pausestall.go:27

**Issue:** While a hub pause overlaps the lym one, `holdKnockOffs` stamps `HeldAt` on the recorded pause stall.
Once the hub pause lifts, `readPauseStall` returns that stall as recorded, and `chaseStall` leaves it alone for as long as the lym pause stands.

### [MEDIUM] A chosen pause over a lym one is still chased

**Location:** internal/tenderengine/pause.go:171

**Issue:** A scope that already has an entry keeps it, and only a hold reason is written onto it.
After the push check's pause, a plain `lym tender pause <slug>` by the operator leaves the lym reason, so the watch chases a pause someone chose.

### [MEDIUM] A paused batten run's child goes unread

**Location:** internal/dobbyengine/runnotice.go:216

**Issue:** The condition admits blocked, failed and awaiting beside running.
The Goal names every batten status that is not running, and the new test row pins the paused state as silent.

### [MEDIUM] The config text states the old behaviour

**Location:** internal/dobbyengine/template.yaml:19

**Issue:** The comment says "chases the orch once" and "never posted", and puts the post this many minutes after the chase.
All three are now untrue, and this is the text an operator reads when setting the key.

### [MEDIUM] The forwarded chase instruction knows no repeat and no wait

**Location:** contracts/stencils/autonomy/autonomy-kind-chase.md:1

**Issue:** The autonomy module wraps each chase in this instruction, which tells the orch to act on it only.
It lists the stall kinds without the lym pause and names no wait.
At `halts` the closing rule asks for a relay to the operator on every chase, which now means one each interval.

### [MEDIUM] The wait command breaks on a gate stall's key

**Location:** contracts/orchrole/role-chases.md:23

**Issue:** The key is `gate-<pid>|<nanoseconds>`.
Typed unquoted, the shell pipes at the bar and the verb runs without `--until`.

### [MEDIUM] A wait silences the stalls its stall covers

**Location:** internal/dobbyengine/knockoff.go:428

**Issue:** The waited stall is chased and not held, so it still covers the unchased stalls at its place.
A question asked during a three-hour wait on a verify is not chased until the wait ends.
The verb's help says the wait keeps one stall quiet.

### [MEDIUM] The loosened chase counts hide wrong repeats

**Location:** internal/dobbyengine/runstall_test.go:71

**Issue:** `requireChases` and the key comparisons asserted every orch line at the review base and now skip each repeat.
No commit of the range carries a `Loosened-Check:` trailer.
The AfterWorkUnderWay row probes an interval into the work and passes, although F1 sends a line there.

### [LOW] The end of a wait can post at once

**Location:** contracts/orchrole/role-chases.md:25

**Issue:** The time since the last chase includes the wait, so at two chases the post is due on the first tick after the wait.
The orch is told only that the stall is chased again.

### [LOW] The pause chase of a batten stop names no batten verb

**Location:** internal/dobbyengine/chaseline.go:85

**Issue:** The line names the batten run as what stands and then only the resume and the hold.
The summary and `doc.go` both claim the batten verbs for every kind of stall.

### [LOW] A question's post asks about the batten run

**Location:** internal/dobbyengine/chaseline.go:127

**Issue:** Questions are read at a batten run's own stop too.
Their post says the question is unanswered and closes by asking how to settle the batten run.

### [LOW] The desktop-launcher section is deleted

**Location:** internal/dobbyengine/doc.go:985

**Issue:** The code in `launcher.go` and `catchup.go` is unchanged, and no goal point asks for the removal.
File comments keep most of the content, so little is lost, but the package doc no longer mentions the behaviour.
The summary does not name the removal.

### [LOW] Unreadable worktrees are passed over in silence

**Location:** internal/beamcli/chasewait.go:78

**Issue:** The refusal then says no dobby has chased the stall, which sends the orch looking for a wrong key.

### [LOW] The pause's way forward can be cut off

**Location:** internal/dobbyengine/pausestall.go:31

**Issue:** The reason opens with a fixed prefix and the moved branches, and ends in the way forward.
The line tells the orch to mend what the reason names, so the cut part is the part it needs.

### [LOW] The study's outcome names no slug

**Location:** docs/research/stall-watch-holes.md:8

**Issue:** The index defines the outcome as each item "with its landing commit or slug", and the three fixes carry neither.

### [NIT] Two posts mix two clocks

**Location:** internal/dobbyengine/chaseline.go:166

**Issue:** The idle post reads "every agent idle since" a time, then "for 33 minutes", where the minutes count from when the stall opened.

### [NIT] The group help leaves out the new verb

**Location:** internal/beamcli/cli.go:41

**Issue:** The sentence lists where the other verbs run from.

## Rejected

- A persistent orch send failure after the first chase holds back the Slack post: the Goal ties the post to the second chase, and the send is tried again on every probe tick.
- A wait dies when an idle agent writes again, because the idle stall's key holds its newest activity: that activity ends the stall, and a new silence is a new stall with a chase of its own.
- The chase of a lym pause comes ten minutes after the quiet window rather than at it: the study gives the idle bound as 30 idle minutes and 10 more.
- `pauseFromIntent`, `HoldRun` and the adopt hold set no lym reason: the first two restore a chosen pause or carry a hold reason, and the third lifts itself when the adopt ends.
- The move of the line renderers to `chaseline.go` is unrequested: the file length limit forces it.

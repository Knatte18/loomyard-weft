---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/severe.go:153
    summary: "The severe memory of a run is wiped whenever the run drops out of the running listing or reads empty, so the same halt key is posted, mentioned and chased again once it reappears. This breaks D7's one post per halt key and D10's bound of one chase and one severe post per stall key. Four paths wipe it: a hold or pause that leaves batten paused (severe.go:133 then the cleanup at :153), a failed autonomy read (the Level seam at dobbydeps.go:1014 returns AutonomyOff with a nil error), a child read as not found (severe.go:175), and an unreadable stop record (childHalt reads no halt key). A pause that covers a still-running run also drops the stall (readStall at severe.go:218), and the lift rebuilds it with Since set to the old status write time, so it is chased at once."
    fix: "Make the memory outlive every condition that is not the end event. (1) In severeHalts, carry a listed run's recorded SevereState unchanged when its batten state is not running or it carries a cancel marker, instead of skipping it. Mark it listed so the cleanup loop at :153 drops memory only for slugs absent from d.runs. (2) In internal/beamcli/dobbydeps.go severeDeps, make Level return an error when the read fails. Add a method beside runAutonomyStamps.level that calls hubgeom.AutonomyWithRefusal, runs tellRefusal as level does, and also returns the read flag. Level then returns an error when read is false, so the existing |level branch at severe.go:138 keeps the recorded memory. (3) In severeRun, return recorded instead of SevereState{} when ReadChild reports not found. (4) Add a HaltUnread bool to ChildReading in internal/dobbyengine/runnotice.go, set by readNoticeChild when childHalt's stop-record read fails (internal/battencli/dobbynotice.go:140), and have severeRun return recorded while it is set. (5) In readStall, while covered, return the recorded stall with a new StallState field such as HeldAt set, instead of nil. chaseStall sends nothing for a stall with HeldAt set, and the stall's post leaves next.Posts so its reminders stop. A stall of the same key after the lift carries HeldAt over, and only a new key starts a fresh stall. In internal/dobbyengine/severe_test.go, add rows that fail today: an operator halt posted, then the run listed paused, then running again with the same key, posting once; a Level seam returning an error between two ticks, posting once; a settle: orch halt chased, then covered, then uncovered with the same key, giving one chase and, under full, no severe post."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/severe.go:285
    summary: "Under full with the orch's slack button off, a failed send of the stall post's line to the orch is only logged. PostedAt is already set, so the line is never retried and, since the relay drops the Slack copy, the stall reaches no one. The chaseStall doc says a send that fails is tried again on the next probe tick."
    fix: "Add a StallState field such as OrchSentAt (json orch_sent_at, omitzero). In chaseStall, once PostedAt is set and OrchSentAt is zero, read Reach on each probe tick and send the post line through seams.Orch while the button is off or unreadable. Set OrchSentAt only after the send succeeds, or once Reach reads the button on. Update sameSevere to compare the new field. Add a severe_test.go row whose Orch seam fails on the first call after the stall post and succeeds on the next tick, expecting the line once in the orch list."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbydeps.go:1017
    summary: "The chase needs a recorded orch strand: requirePosted turns no recorded strand into an error. With no orch strand, every probe tick fails the chase and leaves ChasedAt zero, so under full the stall is never posted to Slack. The escalation meant for an orch that does not settle a halt is blocked by an absent orch, and the failure logs a Warn on every probe tick."
    fix: "Let the Orch seam tell no recorded strand apart from a failed send. Have it return a sentinel error, such as a new exported dobbyengine.ErrNoOrchStrand, when orchcli.NotifyRunFrom reports posted false with a nil error, instead of going through requirePosted. In chaseStall, on that sentinel, set ChasedAt to now and log once per episode through d.severeFailures under slug+\"|orch\", so the full-level stall post follows one interval later. Log every other Orch failure through the same episode set instead of logger.Warn on every tick. Add a severe_test.go row under full whose Orch seam returns the sentinel, expecting the stall post one interval after the chase was due."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/dobbyengine/severe.go:217
    summary: "The board entry asks to build the unbuilt parts of the merged body, and D10 names three stalls: a settle: orch halt, an agent's open question in creel keyed question-<id>, and a dead driver. The diff builds only the halt and the dead driver. No Added after Discussion entry drops the question chase. The change description says the creel probe does not exist, but internal/creelengine/chase.go:49 isOpenQuestion already tells an open question apart from an unread reply, so only an exported probe over it is missing."
    fix: "Build the question stall. Export a creelengine probe over isOpenQuestion that lists a strand's own open questions with their ids and send times (internal/creelengine/verbs.go beside AwaitsReply). Wire it through a new SevereDeps seam that reads the open questions of the run's agents. In readStall, add a stall kind question keyed question-<id>, starting at the question's send time and ended by its answer or settle. Cover the chase, the full-level post and the end event with severe_test.go rows. Drop the gap sentence from docs/research/orch-unattended-rules.md and the matching Design decisions bullet from _lym/landing/summary.md. If the run's parent rules the omission acceptable, the change description must say so instead."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:89
    summary: "The orch role's Notices section says \"Only these reach you\" and lists every line the dobby sends. It still omits the new [dobby chase] line, the [operator] severe halt stall line the dobby sends while the slack button is off, and the dobby's Slack reach warning. An orch reading the role meets mail it says cannot arrive."
    fix: "In contracts/orchrole/orch-role.md under ## Notices, extend the Dobby's own lines bullet to name the Slack reach warning. Add a bullet for lines opening [dobby chase] and for an [operator] severe halt line from the dobby, each saying that role-autonomy.md's Chases and Severe halts sections say how to handle them."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/severe_test.go:36
    summary: "No severe_test.go row drives a failing seam or the memory-lifetime branches. Every fake in newSevereHarness returns nil, so these behaviours of the diff are unpinned: a failed Slack post or chase retried on the next probe tick, the Reach error sending the stall line to the orch, a failed reach-warning Notice retried, memory dropped for a run that left the listing, and the reminder memory cleared when the presence is no longer away (waitreminder.go remindOfWaits). The hold row AHoldAfterTheChaseGetsNoSeverePost sets only pause.Covered while batten stays running, so it does not reach the paused-listing branch."
    fix: "Give severeFake error fields for its Slack, Orch, Reach and Notice seams. Add table rows to TestSevereHalts_OperatorVerdictIsPosted and TestSevereHalts_StallChase for: a Slack post failing once and then succeeding (one post), an Orch chase failing once (one chase, one tick later), Reach returning an error under full (the line goes to the orch), and a run dropped from the harness listing (memory cleared). Add a row to TestSevereHalts_SlackReachWarning whose Notice fails once (one warning, next tick), and one to TestSevereHalts_RemindersStopAtTheEndEvent where presence turns back and then away (a reminder at once). The paused-listing and lift rows belong to F1's fix."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md#Merge danger"
    summary: "The change description calls the door two-way, but the change pushes messages outward. The dobby posts severe halts and stalls to Slack, and the relay now mentions the operator so their phone is notified, which loom-final-summary-spec.md classes one-way. The blast radius dobby names less than the diff can break: the change also rewrites the Slack relay's outbound post path for every orch (internal/slackengine/outbound.go postMessages) and the orch's autonomy role text."
    fix: "In _lym/landing/summary.md under ## Merge danger, set the line to **Door:** one-way and the blast radius line to **Blast radius:** hub."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/severe.go:242
    summary: "A dead-driver stall is carried across ticks by matching its row alone. A driver that is revived and dies again at the same row between two probe ticks keeps the old key, Since and ChasedAt, so the new death gets no chase or post of its own. This contradicts the change description's claim that a revive and a later death at one row are separate stalls."
    fix: "Also match the recorded driver stall on the child's status modification time. Record child.Modified in a new StallState field when the stall opens, and carry it over only while child.Modified equals the recorded value. A changed value means the status was written by a revived driver, so a fresh stall with a new key opens. Add a severe_test.go row that moves child.Modified between two dead readings at the same row and expects two chases."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/severe.go:350
    summary: "warnSlackReach returns before it clears the SlackReachWarned latch while no run is autonomous. An episode that ends because autonomy turned off is never closed, so a later autonomous run with the button still off gets no warning. D12 asks for a warning again after the cause cleared and returned."
    fix: "In warnSlackReach, when autonomous is empty and warned is true, call d.saveSlackReachWarned(false) before returning. Add a TestSevereHalts_SlackReachWarning row: button off and warned, level false for one probe, level true again, expecting two warnings."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/severe.go:24
    summary: "The severe-halt line prefix is a wire contract between the dobby, which writes it, and the Slack relay, which parses it, but it is declared twice. The copies are severeHaltPrefix in dobbyengine and SevereHaltPrefix in internal/slackengine/severemention.go:15, which differ by a trailing space, and no test runs a dobby-rendered line through the relay's parse."
    fix: "Add a test in internal/beamcli, which imports both engines, that runs the line a dobby severe post renders through slackengine's header parse. It needs an exported way to render that line or parse that header, and those are unverified: neither severeHaltLine nor severeHaltHeader is exported today. Alternatively declare the prefix once in a package both engines may import, after checking that internal/slackengine may import it."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/beamcli/dobbydeps.go:1051
    summary: "decisionRecordedAfter and dobbySlackReach carry their own logic with no test. decisionRecordedAfter reads a missing decision record as false and compares the file's modification time with since. dobbySlackReach reads the button from the forwarding record and the operator from the setup file."
    fix: "Add a tier-0 table test in internal/beamcli over a hubforge hub. For decisionRecordedAfter: a missing record reads false, and a record written after since reads true. For dobbySlackReach: the button off, and a setup with no operator id."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/slackengine/severemention_test.go:49
    summary: "These relay mention branches have no row. A hub with no configured operator mentions no one. A failed or no-open-channel post records no mention, so the retry mentions. A failed MentionWindow read means no window. A multi-line body is parsed by its first line only. The slackcli wiring of MentionWindow to slack.remind_after_min has no row either."
    fix: "Add rows to TestOutboundRead_SevereHaltPostMentionsTheOperator: a multi-line keyed body (mention on the first post, none on the repeat), and a fakeHub whose MentionWindow returns an error (both posts mention). Add an outbound harness variant with an empty operator id (no mention), and a post that fails once then succeeds (one mention). The harness support for an empty operator and a failing post is unverified: newOutboundHarness was not read."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbynotice_test.go:212
    summary: "TestReadNoticeChild_HaltFacts calls the helper childHalt directly, so dropping the assignment child.Halt = childHalt(...) in readNoticeChild fails no test. Its rows also miss a missing stop record and a history index out of range."
    fix: "Assert the Halt field through readNoticeChild in TestReadNoticeChild, or move the HaltFacts rows to call readNoticeChild over the same task worktree. Add rows for no stop record and for an index past the history, both expecting a zero HaltReading."
---

### [BLOCKING] The severe memory is wiped by conditions that are not end events

**Location:** `internal/dobbyengine/severe.go:153`
**Issue:** `severeHalts` writes an empty `SevereState` for a listed run whose batten state is not `running`, which is what a hold leaves.
It does the same for a run whose level reads off, and `runAutonomyStamps.level` returns `AutonomyOff` with a nil error when the read fails (`hubgeom/autonomy.go:72`).
`severeRun` also returns an empty state for a child read as not found.
An unreadable stop record reads an empty halt key, and the post is then filtered out.
When the condition clears and the halt still stands under the same key, the post goes out again and mentions the operator again once the relay's window has passed.
A pause covering a running run drops the stall, and the lift rebuilds it with `Since` from the old status write, so the chase fires at once.
Under `full` a second severe post follows one interval later.
D7 posts a halt once by its key, and D10 bounds one chase and one severe post per stall key.

### [MEDIUM] The stall line to an orch whose button is off is never retried

**Location:** `internal/dobbyengine/severe.go:285`
**Issue:** `PostedAt` is set before the orch send, and a failed send is only logged.
With the button off the relay drops the Slack copy, so after one failed send the stall reaches nobody.
The doc comment promises a retry on the next probe tick.

### [MEDIUM] An absent orch strand blocks the chase and the full-level stall post

**Location:** `internal/beamcli/dobbydeps.go:1017`
**Issue:** `requirePosted` makes a missing orch strand an error, so `ChasedAt` never gets set and the stall post under `full` never comes.
It also logs a Warn on every probe tick.

### [MEDIUM] D10's open-question chase is not built

**Location:** `internal/dobbyengine/severe.go:217`
**Issue:** The board entry asks for the unbuilt parts of the merged body, and D10's second stall is an agent's open question in creel.
Nothing at the review base drops it, and `isOpenQuestion` in `internal/creelengine/chase.go:49` already makes the distinction the change description says is missing.

### [MEDIUM] The orch role's closed notice list omits the new dobby lines

**Location:** `contracts/orchrole/orch-role.md:89`
**Issue:** "Only these reach you" does not list the `[dobby chase]` line, the dobby's `[operator] severe halt` stall line sent while the button is off, or the reach warning.

### [MEDIUM] No test drives a failing seam or the memory-lifetime branches

**Location:** `internal/dobbyengine/severe_test.go:36`
**Issue:** Every severe fake returns nil, so no row pins the retry paths, the Reach-error routing, the Notice retry, the listing cleanup or the reminder reset on presence change.

### [MEDIUM] The merge-danger door and blast radius understate the change

**Location:** `_lym/landing/summary.md#Merge danger`
**Issue:** The dobby now posts messages to Slack that notify the operator's phone, and the spec classes anything pushed outward as one-way.
The change also alters the relay's outbound path for every orch and the orch's role text, which `dobby` does not cover.

### [LOW] A driver stall is matched by its row alone

**Location:** `internal/dobbyengine/severe.go:242`
**Issue:** A revive and a later death at the same row between two probe ticks keep the old key, contrary to the change description's claim.

### [LOW] The reach-warning latch is not cleared when autonomy turns off

**Location:** `internal/dobbyengine/severe.go:350`
**Issue:** The early return for no autonomous run leaves `SlackReachWarned` set, so the next episode with the same cause is silent.

### [LOW] The severe-halt prefix is declared twice with no joining test

**Location:** `internal/dobbyengine/severe.go:24`
**Issue:** The writer and the parser of the wire prefix hold separate literals, and a change to one would go unnoticed.

### [LOW] The beamcli severe wiring has no test

**Location:** `internal/beamcli/dobbydeps.go:1051`
**Issue:** `decisionRecordedAfter` and `dobbySlackReach` carry logic of their own that no test runs.

### [LOW] Relay mention branches have no row

**Location:** `internal/slackengine/severemention_test.go:49`
**Issue:** No row covers the no-operator branch, a failed post leaving no mention recorded, a failed window read, a multi-line body, or the slackcli window wiring.

### [LOW] The child read's halt assignment is untested

**Location:** `internal/battencli/dobbynotice_test.go:212`
**Issue:** The test calls `childHalt` directly, so it does not cover `readNoticeChild` carrying the facts. Two branches of `childHalt` also have no row.

## Rejected

- The affected-set lens's note that creel's `RelayPostReady` refuses the dobby's Slack post while the button is off: `slackRelayCheck` in `internal/creelengine/verbs.go:231` skips the check for a program sender, so the dobby's posts are stored.
- The tests lens's memory-lifetime finding: merged into F1, whose fix adds those rows, and F6.
- The affected-set lens's reading of the duplicated prefix as a PATTERN-code-conventions breach: the rule covers names and paths that can go stale, and a message prefix is a wire format, so the duplication stays a LOW consistency finding.

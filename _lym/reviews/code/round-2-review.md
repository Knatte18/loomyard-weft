---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: design
    location: internal/dobbyengine/severe.go:236
    summary: "A stall that first opens while a pause covers the run is never recorded, so the lift chases it at once instead of one beam.halt_chase_min interval later. The covered branch of severeRun (severe.go:236) and the paused-listing branch of severeHalts take only holdSevere(recorded), so they never read a new halt stall or question. After the lift, readRunStall and readQuestionStalls build it fresh, with Since set to the halt's status write or the question's send time and LiftedAt zero. chaseStall (severe.go:399) then counts from that old Since, and a pause longer than the interval brings an immediate chase, and under full the severe post one interval later. This is the rest of F1's lift-rebuild path, and it breaks role-autonomy.md's Chases rule that one not yet chased is chased beam.halt_chase_min minutes after the lift. The orch's own hold right after a halt, before the dobby's first probe tick reads it, reaches it, and so does a question an agent asks during a hold."
    fix: "In internal/dobbyengine/severe.go, give the run's memory its own pause record. (1) Add two fields to SevereState: HeldAt time.Time `json:\"held_at,omitzero\"`, when a pause first covered the run, and LiftedAt time.Time `json:\"lifted_at,omitzero\"`, when the last pause over the run lifted. (2) In holdSevere, set held.HeldAt to memory.HeldAt, or to now when that is zero, and carry memory.LiftedAt over. Both the paused-listing branch and the covered branch already go through it. (3) In severeRun's uncovered branch, compute lift := recorded.LiftedAt, set lift = now when recorded.HeldAt is non-zero, and set next.LiftedAt = lift with next.HeldAt left zero. (4) Pass lift to readRunStall and readQuestionStalls. A stall that matches no recorded one gets stall.LiftedAt = lift when lift.After(stall.Since), so chaseStall counts its interval from the lift. (5) Compare HeldAt and LiftedAt in sameSevere. (6) In severe_test.go's TestSevereHalts_StallChase, add a row whose setup sets f.pause.Covered = true before the first probe, so the settle: orch halt opens under the pause. It probes after an hour, then sets f.pause.Covered = false and probes after one minute, nine minutes and one more minute. It expects one chase on the last probe and none at the lift. Add a second row whose question is set into s.questions while covered, expecting the same timing. Unverified: that both rows fail before the change. From the code as read, the first chase comes on the first probe after the lift."
prior:
  - id: F1
    status: open
    answer: "The memory now outlives a paused listing, a cancel marker, a failed level read, a child not found and an unreadable stop record. A stall recorded before a pause is held and counts its interval from the lift. A stall that first opens under the pause is still rebuilt at the lift with its old Since and chased at once. It is carried at MEDIUM, since it brings an early chase but no repeated post."
  - id: F2
    status: resolved
    answer: "OrchSentAt holds the owed line, and the line is sent again each probe tick until it lands. AFailedLineToTheOrchWithTheButtonOffIsTriedAgain pins it. Reading the button once, at the post, is sound: the relay dropped the Slack copy then."
  - id: F3
    status: resolved
    answer: "The Orch seam maps posted false to ErrNoOrchStrand. Under full it counts as chased, and under true it is retried. The failure is logged through severeFailures once per episode. The two NoOrchStrand rows pin both levels."
  - id: F4
    status: resolved
    answer: "The question stall is built over the new open-questions verb, keyed question-<id>, and ended by an answer or a settle. Its chase, its full post and an unread listing are pinned. The research note and the change description describe it truthfully."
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
    answer: "The latch clears only when no listed run has autonomy on or an unread level. AutonomyTurnedOffAndOnWarnsAgain and APausedRunEndsNoEpisode pin both sides."
  - id: F10
    status: resolved
    answer: "TestSevereHalts_OperatorVerdictIsPosted asserts every dobby post opens with slackengine.SevereHaltPrefix, which joins the writer to the parser."
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
---

### [MEDIUM] A stall that opens under a pause is chased at once on the lift

**Location:** `internal/dobbyengine/severe.go:236`

**Issue:** Under a covered pause, `severeRun` keeps only `holdSevere(recorded, now).Stalls`.
Under a paused listing, `severeHalts` takes `holdSevere(recorded, now)` without calling `severeRun`.
Neither reads a halt or question that opened during the pause, so no held record of it exists.
On the first uncovered probe, `readRunStall` builds the halt stall with `Since: child.Modified`.
`readQuestionStalls` builds a question stall with `Since: question.Asked`.
Neither has `LiftedAt` set, because `liftStall` runs only on a recorded match.
`chaseStall` then counts from `Since`.
After a pause longer than `beam.halt_chase_min`, the chase goes out on the lift's first probe,
and under `full` the severe post follows one interval later.
`contracts/orchrole/role-autonomy.md`'s Chases section promises that a stall not yet chased is chased `beam.halt_chase_min` minutes after the lift.
`internal/dobbyengine/doc.go` says one not yet chased counts its interval anew from the lift.
The existing rows `AHoldBeforeTheChaseCountsTheIntervalFromTheLift` and `APausedRunIsNeverChased` cover a stall recorded before the pause and a pause that never lifts, so neither reaches this path.

## Rejected

These observations are below `BLOCKING`, and none is a prior finding, so this incremental round does not raise them.
The parent may want them as board notes.

- `chaseStall` and `severeRun` log a failed Slack post with `logger.Warn` on every probe tick (`severe.go`, the two `Slack` calls), while the orch sends beside them go through the `severeFailures` episode set.
  A creel outage therefore logs one Warn per open halt per probe tick.
  The wait reminders' existing failure log does the same, so it matches the surrounding code.
- `warnSlackReach` reads the reach only while a driven run is autonomous.
  With every autonomous run paused, a button pressed and released again during the pause ends no episode, so the second off-period gets no warning.
- A severe post whose line to the orch is still owed (`OrchSentAt` zero, button off) is never sent once a pause holds the stall:
  `chaseStall` returns early for a held stall, and a chased stall stays held after the lift.
  Reaching it needs both a failed send and a pause, and the orch's own hold means the orch already knows of the run.
- Branches with no row: a `Pause` read error, a `DriverAlive` read error and a `ReadChild` error in `severeRun` and `readRunStall`, a failed `DecisionAfter` read, a `Reach` read error inside `warnSlackReach`, and the `beamcli` wiring that maps `posted == false` to `dobbyengine.ErrNoOrchStrand`.
  The `noticeFake` seams for `Pause` and `DriverAlive` always return a nil error, so no row can reach those branches today.
- The change description's `Creel probe` bullet also holds the `lym loom resume` wording, the `full` stall post, the button-off line, the end events and the pause rule, none of which is about the probe.
  Each claim is true; only the bullet's grouping is off.

Focus items settled with no finding:

- The halt facts read in `childHalt` and their `HaltUnread` flag, the `Level` seam's error, and the memory kept over a cancel marker, a child not found and an unreadable stop record each keep one post per halt key.
  A real end event still clears the memory: a transition, a revive, an answer, a level that reads off, and the state entry `recordOwed` drops for an unlisted or done run.
- A driver stall is carried only while `StatusModified` equals the child's write time, so a revive and a second death at one row open a new stall.
  The `SlackReachWarned` latch clears once autonomy is off on every listed run.
- All three stall kinds are built: a `settle: orch` halt, a dead driver past its cap, and an agent's open question.
  `isOpenQuestionOfThisHub` in `internal/creelengine/sweep.go` limits the question listing to this hub's own strands' questions held by a strand.
  `docs/research/orch-unattended-rules.md` and the change description describe the result truthfully.
- `contracts/orchrole/orch-role.md` lists the chase line, the stall line sent while the button is off, and the reach warning.
  The dobby sends the orch no other new line: the halt post and the reminders go to the Slack program.
  `one-way`/`hub` covers the outward Slack posts and the relay's rewritten post path in `internal/slackengine/outbound.go`.

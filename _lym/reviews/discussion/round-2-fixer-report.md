---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "Made as proposed, plus one rule the proposal left out: the module also passes the named waiting issues, and the verb keeps such an issue out only while the listing shows it untrusted, since `listIntake` in internal/dobbyengine/intake.go drops a waiting issue once it is no longer open and untrusted and then takes it like any trusted issue. The left-out list therefore marks each issue untrusted where it is, so the module can drop a named waiting issue the way `listIntake` does."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The proposal had the run relay drop a taken-over held halt that rests on an escalated round. The self-check showed that a drop leaves the run halted with no line to anyone, because such a halt carries no knock-off. So the record sends it to the orch unrelayed, as a stale run relay sends its items, and D3 makes it a stop the orch settles. Every other part of the proposal was made as written."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

# Round 2 fixer report

Every premise was checked against the code at this worktree's HEAD before any edit, and every one holds:
`internal/stopclass/actions.go` (the `budget-accept` and `blocking-escalate` cells and the `noOverride` rows),
`internal/arbiterstop/budget.go`, `internal/dobbyengine/triageagent.go`, `internal/dobbyengine/triage.go`,
`internal/boardengine/triageguard.go`, `internal/dobbyengine/intake.go`, `internal/dobbyengine/loop.go`,
`internal/boardcli/intakestart.go`, `internal/autonomyengine/release.go`, `internal/creelcli/goclient.go`,
`internal/hubreconcile/reinterpret.go` and `internal/hubreconcile/hubreconcile.go`.

## Changes

- F1, D2: the arbiter bullet now says that `budget-accept` reads `lym` at `halts` and `none` at `full`, so the accept stays at `halts` and is new at `full`.
  It also says the new step at `halts` is the escalation, since `blocking-escalate` reads `none` there today.
  The continue keeps its place, and the self-check corrected the order in which the budget rules hand a round on.
  In the list for a hub at `halts`, the accept item is replaced by the escalation.
  A new sentence says a hub at `full` gets the accept as new, and D10's notice item names both changes.
  The D2, D3 criterion carries the continue condition.
- F2, D8 Triage: "The record has an end" sets four rules: the past-deadline hand-on goes out once and the record is then removed, a failed conclusion is retried, an older build's agent and bare record are handled, and the record is marked ended before the strand stops.
  This replaces the sentence that mailed on every attempt.
  The separate sentence on an older build's agent is folded into the third rule.
  The D8 `dobbyengine` criterion is extended.
- F3: D7 leaves a note titled `Decision for <slug>:` out of triage lines, and splits each level's notes by their own `note-to-task` verdict.
  D8's verb now leaves out each note it may not take and names it, and refuses only when no note is left.
  A module line with no note left is dropped and not mailed.
  D6 adds that drop beside the live-agent drop.
  The module flow test and the `boardcli` criterion are extended.
- F4, D10: the drift bullet lists each place it carries.
  The hub base file, profile blocks and `run_settings` each have one marker.
  Each worktree's tracked drift.yaml has a tracked marker of its own in that worktree's records.
  Local layers are carried once per machine beside the build stamp, as `carryAutonomyLevels` does.
  PATTERN-lym-files decides the marker's name and place.
  The D1, D10 criterion gains a worktree that is mid-merge at the first walk.
- F5: D7 makes a sweep line only while the module runs.
  It also gives the run relay's instruction to put a `module`-cell line to the operator while the module does not run.
  D8's verb refuses where the worktree's own level does not run the module.
- F6: D8 Intake now has the verb print the left-out issues that a fresh listing still shows open.
  The module passes the named waiting issues, and the conclusion carries the failed and waiting issue numbers.
  D7's intake timer runs only while the dobby schedules, and does nothing under `intake@full: operator`.
  The criterion adds a second interval.
  The change beyond the proposal is given in the frontmatter.
- F7: D8 Release now states what an offer compares and that `release-offers` prints each of those `revised` values.
  D5 converts `Offered` and `Pending` at the first read and names the bound.
  The D5 criterion adds a draft that was already offered.
- F8, D4: the rows that are closed to overrides today stay closed, with the reason for `end-review`.
  The D1, D4 criterion adds them.
- F9, D4: the mail-only rule is limited to `note-to-task` steps, and `research-note` and `note-remove-merge` are named as the orch's own steps.
  The lines leave out research notes, as `orchPromotesResearch` decides.
- F10, D5: the old `autonomy/tick.json` is removed at the takeover.
  The mailbox is read once at the takeover, and is read whole because `ReadAll` acknowledges all mail.
  Only replies to taken-over originals and run posts are acted on, and the rest is logged and dropped.
  A taken-over held halt on an escalated round goes to the orch; the frontmatter gives the reason it differs from the proposal.
- F11: D8 Tidy keeps a per-report cache of what was removed and skipped, and mails a report that is handed over again from that cache.
  D7 says a tidy report whose mail failed is handed over again.
- F12: the conditional `task`-line sentence is deleted from D12, and Open risks now reads "None is open."
  In the support log, Q11 is marked resolved and the Review rounds line names the parent's added entry as F25's answer.

No test was added or changed, since the target is a decision record, so no red-check applies.

## Self-check

The four forks each returned a report.

- fix-consistency, MEDIUM: D6's `operator` branch did not name the intake timer's exception. fixed: D6 now names it.
- fix-consistency, LOW: D7's outcomes left out the drop of a line with every note left out, and D6 and D8 disagreed on what follows. fixed: D7 adds the outcome, and D6 is reworded.
- fix-consistency, LOW: the record's field list lacked the mailed and ended marks. fixed.
- fix-consistency and fix-way-forward (merged), MEDIUM: the worktree-level refusal had no way forward, and the `halts` way forward was attached to a refusal that a caller at `halts` never reaches. fixed: each refusal now has its own way forward and the case that reaches it.
- fix-consistency, LOW, and fix-claims, MEDIUM (merged): the claim that the continue always comes first is false. An unreadable input, and a round whose every open BLOCKING finding is deferred while the accept is closed, go on at once. fixed: D2, its Rationale, the D2, D3 criterion and the support log's Q5 now carry the order of the budget rules.
- fix-way-forward, LOW: the past-deadline hand-on did not say who mails it or what triggers the removal. fixed: the module's hand-over or the run relay mails it, and the removal waits for the mailed outcome.
- fix-proposal and fix-way-forward (merged), MEDIUM: a new worktree had no drift marker, so a `false` set before its first walk was dropped. fixed: a worktree made after the change is made with the marker.
- fix-proposal, MEDIUM: dropping a taken-over held halt leaves the run halted unseen. fixed differently from the review's F10: it goes to the orch unrelayed.
- fix-proposal, LOW: the bound on offer conversion has no time limit on a hub at `halts` at the upgrade. fixed: D5 states that the bound lasts until the module first runs.
- fix-proposal, LOW: a line dropped for having every note left out could be lined again every tick in silence. fixed: the dobby logs the drop once per episode.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.

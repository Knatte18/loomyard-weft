---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "The fix took option (b), and a reply under a reminder line now reaches the orch with that line quoted, which the D6 criterion covers. But the path D6 names for a knock-off older than 24 hours, its latest reminder line, exists only for the knock-offs the dobby posted itself and for waits at two rows. Carried as F6."
  - id: F2
    status: resolved
    answer: "D5 drops reads whose subject opens `[slack relay]`; every relay mail to an orch strand opens with that prefix (inbound.go:663, outbound.go:413, keeper.go:623, holder.go:564, bridgechannel.go:204, relay.go:347, bridgeout.go:371-376, bridgein.go:866-871) apart from the forward at inbound.go:777. The LogFilter fields (log.go:69-74), logEntryFor's From, To and Subject (fold.go:729-742), the Stop claim (hookread.go:155), and the turn hook running before the Stop delivery (settings.go:147-153) all match the code. The interrupt claim is pinned to Claude Code's hooks reference, and the D5 criterion covers a turn that read only a notice."
  - id: F3
    status: resolved
    answer: "flattenInto emits leaf keys, and an empty map emits none (changedkeys.go:92-103). ChangedKeys names a key only when the tip differs from both base and parent. Matching the constant or the constant plus a dot covers a leaf cell and a scalar `autonomy_cells` alike, whatever base and parent hold."
  - id: F4
    status: resolved
    answer: "D7 makes `slack-operator-only` a `text` row naming contracts/orchrole/orch-role.md, and states that the turn-end hook still asks Decide for its `lym` cells (wiring.go:154-155). The enforcement value no longer claims that code holds the orch's own posts."
  - id: F5
    status: resolved
    answer: "D8 replaces the deferral with the env module's `vars` precedent and names what is still unverified."
findings:
  - id: F6
    carries: F1
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md#D6
    summary: "D4 says the dobby reminds of an open knock-off until the item's end event, and D6 sends an answer to a knock-off older than threadRetention to its latest reminder line. The dobby reminds only of knock-off posts it recorded itself (KnockOffPost is appended only at internal/dobbyengine/knockoff.go:404, for a halt stamped `settle: operator`, and at :670, for a stall it posted), and of waits at the rows internal/beamcli/dobbydeps.go:904 lists, PR-Review and Sampler-Session. A held run's stall posts are dropped from that record so their reminders stop (holdKnockOffs, knockoff.go:445-463). The `[operator] held <slug>:` line (internal/autonomyengine/held.go:180, and the orch's), `[operator] split ready` (contracts/orchrole/role-raddle-split.md:9) and `[operator] merge ready` (contracts/orchrole/role-beams.md:77) are recorded nowhere, so they get no reminder line. After 24 hours, a thread reply under one of them is silently dropped, there is no reminder thread to answer under, and D4 lets the item wait forever."
    fix: "In D4, replace `The dobby reminds of an open knock-off under slack.remind_after_min while the presence is slack, as it does today, until the item's end event.` with what the dobby reminds of. It reminds of a knock-off post it made itself: a halt stamped `settle: operator` (internal/dobbyengine/knockoff.go:400-404) or a stall it posted (knockoff.go:670), but not while a pause record covers the run (holdKnockOffs). It also reminds of a wait at a row the wiring lists, PR-Review or Sampler-Session (internal/beamcli/dobbydeps.go:904). Then state that a `held`, `split ready` or `merge ready` line, and a knock-off the orch relays, get no knock-off reminder. In D4's Rationale, narrow `The hold machinery and the reminder exist` to the knock-offs the dobby reminds of. In D6's bullet on `scanThreads`, replace `So the operator answers an older knock-off under its latest reminder line, or top-level naming the slug.` with two cases. Past `threadRetention`, an answer to a knock-off the dobby reminds of, or to a reminded wait, goes under its latest reminder line or top-level naming the slug. An answer to any other knock-off reaches the orch only as a top-level message naming the slug, and a thread reply under it is not read. Unverified: whether a halt the orch relays as a knock-off without a `settle: operator` stamp later becomes a stall the dobby posts and reminds of at `full`. I read the stall post path (knockoff.go:640-675, gated on `lymActs(stopclass.ActionKnockOff, level)` and `slowKind`), but not whether such a halt is classified as a postable stall. If it is, name that halt among the reminded knock-offs."
---

### [BLOCKING] An older knock-off's answer path rests on reminders that several knock-off kinds never get

**Location:** `_lym/discussion/decision-record.md#D6` (with D4's reminder sentence and Rationale)

**Issue:** Round 2's F1 is fixed as asked: `readThread` takes a reminder line as a thread's parent and quotes it, and the D6 criterion covers both reminder forms.
The bound is stated too: a thread whose parent is older than `threadRetention` is not read.
But the path D6 names for an older knock-off, its latest reminder line, rests on D4's claim that the dobby reminds of every open knock-off.
The code reminds only of posts the dobby recorded in `KnockOffPost`, which it appends at two sites, both for its own posts (`internal/dobbyengine/knockoff.go:404`, `:670`).
It also reminds of waits at PR-Review and Sampler-Session (`internal/beamcli/dobbydeps.go:904`).
`holdKnockOffs` drops a held run's stall posts so their reminders stop.
The `held` line, posted by the autonomy module (`internal/autonomyengine/held.go:180`) or the orch, and the orch's `split ready` and `merge ready` lines are recorded nowhere.
At `full` the operator is away, and D4 lets these items wait with no time-out.
After 24 hours, a reply in their own thread never reaches the orch, and no reminder thread exists to answer under.
The only working path is a top-level message naming the slug, and the record does not say that it is the only one for these kinds.
Under D4 the item holds forever.

The rest of the focus resolves:

- D6, reply under a reminder line: it reaches the orch with the line quoted, and the knock-off line names the slug and key, the wait line the slug and row (`waitreminder.go:222,247` match). The D6 criterion covers both.
- D5: the notice prefix filter, the LogFilter query, the Stop claim path and the hook order inside `creelStopHookCommand` all hold against the code (see the `prior` answers).
- D8: the prefix-or-equal match keeps every changed cell out of the landing notice.
- D7: `slack-operator-only` is `text` naming `contracts/orchrole/orch-role.md`, its hook-asked `lym` cells stated. That matches what code holds of the row's text.

## Rejected

- D6 rests on `Replies` returning the thread's parent even when `oldest` lies past it, citing only lym's own interface comment (`internal/slackengine/inbound.go:89-91`) and its fake (`inbound_test.go:519-520`), not Slack's documentation or an observed call. A third-party wrapper's docs say the parent is always included, but I found no source covering the case where `oldest` is set. This is an unpinned tool fact at LOW, which this incremental round may not raise as a new finding.
- D7's `text` value for `slack-operator-only` while Go asks `Decide` for its `lym` cells: not a defect. D7's own rule covers a row whose text binds the orch's steps.

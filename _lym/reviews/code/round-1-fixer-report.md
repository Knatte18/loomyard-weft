---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Carried only the chased stall whose key is the current row's, not every chased row-overrun stall, so a stall of a row the child has left still ends. It is not added to unread, since a chased stall is never chased again."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Added workLive as proposed, and moved the gate-process read ahead of the parent-lock and waiting-row returns, which would otherwise hide a gate process live beside them."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## Changes

- F1: `readRunningStalls` keeps the current row's chased row-overrun stall while the run is at work. The docs say so.
- F2: an agent counts as at work only on a running turn (`SessionState.RunningTurn`).
- F3: the `Agents` seam and `readAgentActivity` return `workLive`, true for a running verify, a gate runner or a cold fixer.
  The operator-waiting rows, which the review left unverified, are all declared waits (`WaitReminders.Rows` and `KnockOff.AwaitRows`).
- F4: `TestKnockOffs_RowOverrunStall/AChasedStallIsNotChasedAgain` covers work under way, a failed agents read and a dead driver.
- F5: a dead driver marks the run in `unjudgedWork`, which keeps the recorded row-overrun stall and opens none.
- F6, F7: the session-state comments and the Warn text name the row-overrun effect.
- F8: the change description lists what counts as work, which live waits do not, and which failed reads keep the stall.
- F9: the way forward names the agent holding the row, in the chase line and in `contracts/orchrole/role-chases.md`.

Red checks, tier 0, each with the covered code broken and then restored:

- `AWaitThatIsNoWorkDoesNotHoldItOff`, both rows: no chase where one was wanted.
- `AChasedStallIsNotChasedAgain`, all rows: chased twice.
- `WorkUnderWayHoldsItOffUntilTheWorkEnds/ADeadDriver`: chased with the `unjudgedWork` mark removed.
- `TestReadAgentActivity_ReadsLiveRunsAndTheWaitMarker`: `workLive` false with a gate runner beside a lock wait.

The last gate run, `lym gate test ./internal/dobbyengine ./internal/battencli ./internal/orchengine`, passed.

## Self-check

- fix-consistency, MEDIUM, `role-chases.md` still named the agent at work: fixed.
- fix-consistency, LOW, `doc.go` implied a failed session-state read keeps the stall: fixed, in the change description too.
- fix-consistency, LOW, the `runNotices` doc omitted the unjudged runs: fixed.
- fix-proposal, LOW, background work no longer holds the overrun stall off: disputed, `every fix worse`.
- fix-code-correctness: no findings.
- fix-affected-set: no findings.

## Disputed

None of the review's findings.

From the self-check: the fix-proposal finding on background work, ground `every fix worse`.
Counting `background` as work again restores F2's defect, where a background task that never ends holds the stall off for good (`internal/shuttleengine/sessionstate.go:63`).
The change description states the exclusion.

## Deferred

None.

## Rulings

None.

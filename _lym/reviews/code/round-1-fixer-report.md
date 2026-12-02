---
dispositions:
  - id: F1
    disposition: deferred
    reason: "Only the severe_test.go DeclaredWait fake is gone, replaced by RunNotices.Quiet = 0. The DeclaredWait, VerifyMarker, TimingMedians and RowPhase fakes in newStallHarness stay: no beamcli test can drive the daemon, since passHarness, the clock and the severe fakes are unexported test code of dobbyengine, so moving the rows needs a decision. The parent decides between exporting a daemon test kit from dobbyengine so a beamcli test can run severeDeps over a real task worktree, and accepting the fakes. The TimingMedians rows also need hubforge to seed five landed archive runs of one recipe, which reportengine.ComputeTiming reads, and a hermetic machine-sleep read, since reportcli.ComputeTiming spawns journalctl."
  - id: F2
    disposition: fixed-differently
    reason: "TestDeclaredWait now writes the plan-ahead record through loomshed.UpdatePlanAhead and the raddle state through loomshed.UpdateRaddleState. The approval file is an empty file, since DeclaredWait only checks that it exists and the writer of its content is an unexported verb of loomcli. The verify marker rows of TestVerifyRunning stay hand-written, so writeRecord stays for them: verifytree has no exported marker writer, and Verify spawns a command, which no tier0 test may do. The parent decides between exporting a marker writer from verifytree and a tier1 test that drives Verify."
  - id: F3
    disposition: fixed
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
    disposition: fixed-differently
    reason: "TestReadNoticeChild writes the child recipe through shedrun.WriteChildRecipe and asserts child.Recipe == darn. The coverage of beamcli's timingMedians conversion is left undone: it needs a hub with landed runs and a hermetic machine-sleep read, the same two gaps as F1."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

## Changes

Two commits fix the findings, and a third fixes the one finding of the self-check.

- `dobbyengine` and `beamcli` fix F1 in part, F3, F4, F5, F6, F7, F8 and F10:
  - `readRunningStalls` returns the kinds whose read failed, and `severeRun` chases no stall of those kinds (F3).
    A kept stall holds no detail, so the idle, overrun, gate and verify kinds all go through it.
  - `readGateStalls` keeps the recorded gate stalls when the task worktree read fails.
    The daemon's `unreadQuiet` set, filled where `runNotice` and `noticeCondition` leave no quiet finding because a read failed,
    makes `readRunningStalls` keep the idle stall (F4).
  - `SevereDeps.TimingMedians` takes the dobby's context, and it is threaded through `severeRun`, `readRunningStalls`, `overrunBound` and `timingMedians` to `reportcli.ComputeTiming` (F10).
  - New rows pin awake time for the gate, verify and overrun stalls (F5), the full-autonomy no-post of an overrun (F6),
    the row sight over a restart and a pause (F7), and a hold under another run's worktree (F8).
    Rows for a failed holders read, a failed worktree read and a failed agents read pin F3 and F4.
  - The question-lift row of `severe_test.go` sets `RunNotices.Quiet = 0` instead of faking a declared wait (F1, in part).
- `battencli` fixes F2 in part, F9 in part and F11:
  tests write the plan-ahead record and raddle state through their owners' writers,
  assert the child recipe read, and add a session-zero row and an absent-worktree row.
- A third commit guards the timing computation against a cancelled context, and names the unread kinds in `dobbyengine`'s doc.

Red-checks, each run through `lym gate test` at tier0 with the covered code broken, then restored; `git diff` showed only the intended changes:

- `TestSevereHalts_GateAndVerifyStalls`, failing with the unread-kind skip removed (the holders-read row),
  with `keep(stallKindGate)` removed (the worktree-read row), with the `underWorktree` test removed (the other-worktree row),
  and with `tick.sleeps` removed from the gate hold's and the verify's `AwakeSince` (the two sleep rows).
- `TestSevereHalts_IdleStall`, failing with the `unreadQuiet` branch removed: the episode was chased twice.
- `TestSevereHalts_RowOverrunStall`, failing with `tick.sleeps` removed (the sleep row), with `paused` removed (the pause row),
  with the persisted sight dropped (the restart and pause sight rows), and with `stallKindOverrun` out of `slowKind` (the Bounds full-autonomy row, which then saw a Slack post).
- `TestDeclaredWait`, failing with the `raddle.Session == 0` guard removed (the session-zero row).
- `TestVerifyRunning`, failing with the `!found` guard removed (the absent-worktree row).
- `TestReadNoticeChild`, failing with `child.Recipe` unset.
- Not red-checked: the `ctx.Err()` guard in `timingMedians`, which no test reaches without a hub with landed runs, and the F1 `Quiet = 0` change of the question-lift row.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the stall section of `doc.go` did not name the unread kinds; fixed.
- fix-proposal: MEDIUM, a cancelled context makes the sleep read fall back, so `timingMedians` could keep a partial report; fixed with a `ctx.Err()` check after `ComputeTiming`.
- fix-proposal: LOW, `unread` also skips the chase of an idle stall that was recorded with a detail; disputed, premise false:
  `StallState.detail` is never persisted, so a kept stall never has a detail, and the delay is one tick per failed read.
- fix-affected-set: no findings; it lists the F1 fakes and the F2 verify marker as the known leftovers, both deferred above.

## Disputed

- The LOW finding of the fix-proposal lens: premise false.
  `internal/dobbyengine/runstall.go` `keep` re-adds recorded stalls, and `StallState.detail` is unexported and never stored, so a recorded stall always chases with an empty detail.

## Deferred

- F1: see its reason above; the parent decides on a daemon test kit exported from `dobbyengine`, or accepts the fakes for the four seams.
- F2, the verify marker rows: the parent decides between an exported marker writer in `verifytree` and a tier1 test that drives `verifytree.Verify`.
- F9, the `timingMedians` conversion test: it needs the hub with landed runs of F1.

## Rulings

None.

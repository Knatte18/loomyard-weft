```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced the diff in `3da2d33cb..HEAD` to the goal points of the board entry's `## Goal`. The record has no `Added after Discussion` entries.

**Decisions**
- **D-op:** Operator decision. Nothing stops a run's commits from reaching origin, and a divergence raises an alarm but never stops pushes or pauses the run.
- **W1:** A diverged or origin-ended branch has its local tip pushed to a rescue branch named from the branch and the time, and kept current each cycle until the divergence is settled.
- **W2:** The run's own branch is never forced, and the run is never paused for this.
- **W3:** The orch alarm names the rescue branch and the way to settle.
- **W4:** Every other place a pusher declines to push (hub pause, Bolt hold, hand-over) is listed, and each one keeps pushing or keeps the commits on origin another way.

**Changes and what they trace to**
- **C1:** `fabriclayout.RescueBranchName`, `Rescue` and `RescueBranchPrefix` (pushtypes.go), `fabricengine.PushRescue` and `rescuedBranch` (rescue.go), and `broadrescue_test.go`. Traces to W1 and W2: the push is fast-forward only and goes to the rescue ref alone.
- **C2:** `fabriccore.RescuesPast`, `fabricengine.PairRefusalStands` and `refusedPushStands`, the beam-aware branch in `runpusher.TargetRefused`, and the `RescuesPast` test row. Traces to W1 and D-op, since a pusher that a `not_fast_forward`, `rewound` or `gone` refusal held could never rescue.
- **C3:** `pushledger.Entry.Rescues`, plus `rescueRunTips` and `withRescue` in prepush.go. Traces to W1 ("keeps it current").
- **C4:** `stopVerdict`, `withResume`, `movedPastSides`, `pushPastStop`, the alarm line and the `TestPrePushCheckGuard` rows. Traces to W1, W2 and W3.
- **C5:** `runpusher.ErrRescueOwed`, `isOwed`, the `attemptPush` branch and the `run_test` row. Traces to W1 ("each cycle").
- **C6:** A hub pause no longer holds a pair's push (`readPause`), the non-board pushers get `pauserecord.SetGateExemptAll`, `reasonPaused` is reworded, and the matching test renames are made. Traces to W4 ("a hub pause … keeps pushing").
- **C7:** Any other stop of the pusher's check now pauses the run and lets the push go (`pushPastStop` with no sides). Traces to W4 and D-op.
- **C8:** `PATTERN.md`, `pattern/PATTERN-pair-remote.md`, and the `loomcli/doc.go`, `runpusher/doc.go` and `pusher.go` Long text and comments. These are forced by C2 through C7.
- I found no change that traces to no decision, and no `Pattern-Departure:` trailer in the range.

**Decisions and the changes that build them**
- **D-op:** built by C5, C6 and C7, but only in part (findings 1 and 2).
- **W1:** built by C1 through C5, but not for a beam pair (finding 3).
- **W2:** built by C1 and C4.
- **W3:** built by C4, but not when the rescue push fails (finding 4).
- **W4:** built by C6 and C7. The list itself is in `_lym/landing/summary.md` under "Every place a pusher leaves a push unpushed", which is enough for "is listed".

**Findings**

1. **MEDIUM, class `scope`.** Location: `internal/loomcli/prepush.go:294-306`.
   - Summary: Outside the pusher, the pre-push check still pauses the run on a diverged or origin-ended branch, against the operator decision that a divergence "never stops pushes and never pauses the run".
   - Evidence: When `c.rescue == nil`, which holds for `newPrePushCheck` (prepush.go:99-101), as used for the pull request record's commit and push and PR-Review's task push, `guard` calls `c.pause()` and returns `pushStop` on an `EntryStopped` or `EntryEnded` verdict. The summary's design decision "Only the pusher's check rescues" chooses this, but no ruling or added entry backs it.

2. **MEDIUM, class `scope`.** Location: `internal/runpusher/run.go:630-634`, with the sides chosen at `internal/loomcli/prepush.go:405` and `:412-420`.
   - Summary: D-op ("Nothing may stop a run's commits from reaching origin") is not built for the side of the pair that did not diverge.
   - Evidence: `movedPastSides` names only the diverged repository side. `attemptPush` then returns the `ErrRescueOwed` error before `deps.Push`, so the run's commits on the other side reach neither its branch nor a rescue branch.

3. **MEDIUM, class `scope`.** Location: `internal/runpusher/targetreads.go:118-121`.
   - Summary: W1 is not built for a beam pair.
   - Evidence: A beam pair still reads `RefusedPushStands`, so once a `not_fast_forward`, `rewound` or `gone` refusal is recorded (pushUntilLevel run.go:408 ends the pusher on that push error), `Start` declines (start.go:149-155). No pusher starts to rescue that pair's tip, so its sync stays stopped. The beam carve-out is the writer's own choice and is not in the board entry.

4. **LOW, class `scope`.** Location: `internal/loomcli/prepush.go:351-363`.
   - Summary: D-op says "A divergence raises an alarm", but a divergence whose rescue push never succeeds raises no alarm.
   - Evidence: The alarm is posted only for a `rescued` entry with `opened` set. A rescue push that keeps failing (for example on auth) is only logged, so the orch never hears of the divergence. Before this change, the pause notice reached it.

I made no tool calls and created no throwaway repositories.

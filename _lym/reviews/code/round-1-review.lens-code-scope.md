```yaml
lens: code-scope
outcome: reported
```

Task: map the diff's changes to the board entry's goal points and the record's added entry, under the code-scope lens.

**Decisions**
- G1: Idea 1. The overrun chase counts a live gate process owned by the run, or an agent mid-turn, as progress, and sends no piecer while it lasts.
- G2: Idea 2. Lym reads a nudge's reply itself.
- A1: The added entry by the parent, "Idea 2 leaves this fix", which drops G2.

**Per change**
- C1: the at-work finding. This covers `activityStamp.atWork`, the `judgeAgents` stamp from `waitLive` or a busy session, `runNotice` filling `d.atWorkRuns`, the `atWorkRuns` field in `loop.go`, and the `shuttleengine` import. It traces to G1.
- C2: `readRunningStalls` opens the overrun stall only when the run is not in `atWorkRuns`. It traces to G1.
- C3: `readRunningStalls` keeps the recorded overrun stall when `unreadQuiet[slug]` holds. It is forced by C1 and C2: an unread at-work finding cannot be judged, so the overrun stall follows the idle stall's keep rule.
- C4: the doc lines in `doc.go`, the `stallKindOverrun` comment, the `AgentRun` session-state comment, and the `runNotices`, `judgeAgents`, `activityStamp` and `readRunningStalls` docs. All are forced by C1 to C3, since the old text went stale.
- C5: the test `TestKnockOffs_RowOverrunStall/WorkUnderWayHoldsItOffUntilTheWorkEnds`. It is forced by C1 to C3.

**Per decision**
- G1 is built by C1 and C2, with C3 to C5 forced by them.
- G2 is built by no change, as A1 asks, so it is no finding.
- A1 is honoured: no change touches nudge-reply reading.

**Findings**

1. MEDIUM, class `scope`. The at-work signal counts more as progress than G1 licenses.
   - Location: `internal/dobbyengine/runnotice.go:373-377`, and `runstall.go:190` that reads it.
   - G1 names two signs: a live gate process owned by the run, and an agent mid-turn. The diff takes the whole of `waitLive` plus any `busy` session state, which covers more than those two:
     - **Background work counts as mid-turn.** `run.SessionState == string(shuttleengine.SessionBusy)` is also true for the `background` cause: a turn that has ended with background tasks outstanding (`internal/shuttleengine/sessionstate.go:63-68`, `RunningTurn` excludes that cause; `judgeTurnEnd` at `:231-233` sets it). `AgentRun.SessionCause` is available (`runnotice.go:114-116`), so "mid-turn" can be read as written. The diff's own comments still say "mid-turn" (`loop.go` `atWorkRuns`, `runstall.go:135`).
     - **`waitLive` holds more than gate processes.** It is also true for a parent-lock wait, a child at an operator-waiting row, and any unheld shuttle wait marker (`internal/battencli/wire.go:649-674`). A run stuck in a parent-lock wait, or on a wait marker, now opens neither the idle stall (already held off by `waitLive` at `runnotice.go:392`) nor the row-overrun stall. `_lym/landing/summary.md:10` lists those waits as at work, a widening the entry does not ask for.
   - Fix: limit the at-work finding to the entry's two signs. For a session, that is a busy state whose cause is not `background`. For a wait, that is a registered gate process or cold fixer of the run, and per the doc line, the verify. Or, if the wider set is wanted, defer it to the parent as a correction to record.

No tool calls were made, and no throwaway repository was created.

```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the decision record's board entry, and report each goal point that no change builds.

**Decisions** (the record is the answer key alone: the `## Goal` board entry; the record has no `Added after Discussion` entries and no `## Rulings`):
- **G1:** find why a pusher stops attempting across a suspend while it keeps its lock, and fix that, so a wake never leaves a target unpushed.
- **G2:** whatever the cause, a newcomer must not defer forever to a lock holder that makes no progress. A liveness check, such as the last attempt against the interval, lets a newcomer take over.
- **G3:** a test reproduces the stuck holder with a fake clock or a blocked push, and shows a newcomer taking over.

**Changes, and what each traces to:**
- **C1, holder record:** `holder.go` `holderRecord`, `holderPath`, `lockAsHolder`; `run.go` NewDeps Lock now uses `lockAsHolder`; `target.go` `pusherLockSuffix`. Traces to G2. The pid is what the takeover ends. The constant is a refactor that `holderPath` forces.
- **C2, stall check:** `holder.go` `stalledHolderGrace`, `holderStalled`, `attemptDeadline`. Traces to G2.
- **C3, takeover in Run:** `holder.go` `endHolder`, `lockOrTakeOver`; `run.go` `Deps.EndHolder`, the NewDeps wiring, and both lock sites in `Run`. Traces to G2.
- **C4, Start counts a stalled holder's lock as free:** `start.go` `start`. Traces to G2. Without it, the dobby tick and resume starts never spawn a newcomer over a held lock.
- **C5, prose:** `doc.go`, the doc comments on `Run` and `Start`, and the `pusher` verb's help in `loomcli/pusher.go`. Forced by C2–C4.
- **C6, tests:** three new `TestRun` rows and one new `TestStart` row. Traces to G3.

**Decisions, and the changes that build each:**
- **G1:** none. No change identifies or removes the cause of the stall.
- **G2:** C1, C2, C3 and C4, with one gap (finding 2).
- **G3:** C6, partly (finding 3).

No change in the diff is unrequested scope.

**Findings**

1. **BLOCKING · scope · goal point G1 is not built**
   - Location: `internal/runpusher` (the diff as a whole); commit 0345f1ee3.
   - Summary: the Aim asks to find why a pusher stops attempting across a suspend and to fix it. The diff only bounds the stall through a takeover. Nothing in it touches any of the three candidates the entry lists (timer or context waits, a hung git or network call, a lost wake), or any other wait.
   - Evidence:
     - `_lym/landing/summary.md` (Design decisions) concedes that the logs "don't show which wait it was blocked in" and that the change "bounds how long any such stall can keep a target unpushed, whatever its cause".
     - The commit's `Root-Cause:` line names the newcomer's deference at the lock, which is G2's gap, not the stall itself.
     - Incident detail the record holds: the board entry had `first_owed` and no `last_attempt`. In that state `nextDue` (`run.go:584-602`) makes the board due at once. So the holder hung before or inside its first attempt, not in an interval wait. That narrows the search to waits reachable with no git child, such as the push round window or the ledger lock, and no change looks there.
   - Fix: identify the wait the holder blocked in and fix it, keeping the takeover as the backstop. If the cause cannot be determined, record that and get a parent ruling that accepts G2 alone.

2. **MEDIUM · scope · G2 leaves a case where the newcomer defers forever**
   - Location: `internal/runpusher/holder.go`, `attemptDeadline`, landing case.
   - Summary: for a landing target whose last attempt landed, `attemptDeadline` answers unknown, so no newcomer ever takes over from that holder. If that holder hangs the way the board pusher did, the target stays unpushed for as long as the holder lives. G2 says "Whatever the cause, a newcomer must not defer forever".
   - Evidence: diff `002-internal-runpusher.diff:131-132` (the case that returns `known` false); `doc.go` line added at diff `:17`.
   - Fix: give that state a bounded liveness signal, or record a parent ruling that accepts the exemption.

3. **MEDIUM · scope · G3 is only partly built**
   - Location: `internal/runpusher/run_test.go`, row `AHolderThatStoppedAttemptingIsEndedAndItsTargetPushed`.
   - Summary: the new rows seed an old ledger entry and fake both `Lock` and `EndHolder`, so no stuck holder exists in them. Nothing shows a newcomer taking a real held lock over: `lockAsHolder`, `endHolder`, the holder record file and the second lock attempt run in no test.
   - Evidence: diff `002-internal-runpusher.diff:219-222` (fake `EndHolder`) and `:246-255` (the row).
   - Fix: add one test that holds the real lock through `lockAsHolder` in a registered process (or the test's own registered child), runs `Run` with the production `Lock` and `EndHolder`, and asserts the takeover.

No tool calls made. No throwaway repositories created.

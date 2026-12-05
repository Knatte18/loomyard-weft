```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points and checked each goal point for a change that builds it.

**Decisions.** The decision record alone is the answer key. It has no `Added after Discussion` entries.
- **G1:** find why the pre-launch path does not take. The candidates named are the arm script missing the window (title match, timing, script lock), a plan falling back to moving after show (parent with no place yet, failed plan), and failed pre-launch checks.
- **G2:** the window opens on its target desktop from the start, every time.
- **G3:** when the arm fails, the run's log names why.

**Changes and what they trace to**
- **C1:** `arm.go` `ArmDesktop` no longer returns "" for an unknown parent place. It waits, re-plans, falls back to `StandInAnchor`, and passes `AnchorCounted` and `AnchorFallback`. Traces to G2, through G1's "parent with no place yet" cause.
- **C2:** `arm.go` `awaitParentBeforeLaunch`, `armParentWait` and `armParentAbsentWait`. The bounded wait, the KWin query after the entry settles, and the give-up log line. Traces to G2, and the give-up log to G3.
- **C3:** `arm.go` pre-launch log line now carries `anchor`. Traces to G3.
- **C4:** `arm.go` `ArmDesktop` doc comment. Forced by C1.
- **C5:** `doc.go` package doc paragraph. Forced by C1.
- **C6:** `arm_test.go` removes the "arms nothing" row and adds three rows. Forced by C1 and C2.

No change lacks a decision.

**Decisions and the changes that build them**
- **G1:** C1 and C2 cover the parent-with-no-place cause. The title-match, timing and script-lock causes and the pre-launch checks get no change. The summary gives a reason for leaving them out: the logs show the script was never loaded. That is a stated investigation result, so it is no finding by itself.
- **G2:** C1 and C2 build it for a parent with no entry, and for a parent that settles within 3s. A parent that settles later still gets a stand-in plan and can be moved after show. The summary's "Design decisions" says so, and this lens raises no finding for it.
- **G3:** C2 and C3 build it for the new wait path. Arm failures that return an error were already logged by `reedcli/armwindowchild.go:86`. A script that loads but misses its window gets no change. See finding 1.

**Findings**

1. MEDIUM · scope · `internal/kwinplace/arm.go:35` (G3 has no change for a script that misses its window)
   - **Summary:** The goal asks that "when the arm fails, the run's log names why". An arm script that loads but never sees its window still leaves no log line. That is the title-match or timing cause the goal names.
   - **Evidence:**
     - `internal/kwinplace/flow.go:257-268`: `disarm` warns only when the unload fails.
     - `internal/kwinplace/runner.go:358-376`: `unloadPlugin` returns nil once the script unloads, without logging that the script was still loaded and so missed the window.
     - `_lym/landing/summary.md`: "Design decisions" declines adding such a log.
     - `_lym/discussion/decision-record.md:13`: the goal line.
   - **Fix:** When the placement's disarm finds the arm script still loaded, log that the armed script never saw the window, naming the title it matched on. Or have the parent rule the omission in or out of scope.

Tool calls: none. Throwaway repositories created: none.

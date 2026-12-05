```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each branch and error path the diff adds or changes in `internal/kwinplace/arm.go` with one concrete input each.

**Branches run**
1. `ArmDesktop`, a window that needs no anchor (prime, mode `same`): the anchor is the current desktop and the target is the current one, so it returns `""`. Correct.
2. `ArmDesktop`, a settled parent entry whose window is on `d2`: `Anchor` is known and the desktop exists, so it anchors on the parent's place with counted and fallback both false. This matches `placeLocked` at `flow.go:344`. Correct.
3. `ArmDesktop`, a settled parent entry whose `LastDesktop` is `""` and whose window is not shown: known is true but `hasDesktop("")` is false. It skips the wait and takes the stand-in with fallback true, which matches the `default` branch at `flow.go:348`. Correct.
4. `ArmDesktop`, a parent with no entry, `ParentTitle` set to `T9!`, and window 9 on `d2`: `awaitParent` uses `armParentAbsentWait` of 1s, sleeps once for 1s, then returns "no entry … at least 1s". ctx is fine, so it logs and returns the original snap with fresh places. `StandInAnchor` finds the window by its title, picks `d2` with counted false and fallback true, and the arm goes to `d2`. Correct.
5. `ArmDesktop`, an unsettled parent entry that settles during the first sleep: `awaitParent` returns nil and `Query` runs again. The fresh snap and places are read, `Anchor` finds the window where it now is, and the plan uses it. Correct.
6. `awaitParent` on the waiter copy with an unsettled entry and a deadline of now+3s: it sleeps 1s, then 2s, then `remaining` is 0. It returns "did not finish within 3s", and that figure comes from the copy's `parentWait`. Correct.
7. `awaitParentBeforeLaunch`, an unsettled entry that never settles while the parent's window appears in KWin during the 3s wait: it returns the snap taken before the wait. Wrong result, see F2.
8. `awaitParentBeforeLaunch`, ctx expiring during the wait (the 7s `ArmVerbBudget` after a slow first `Query`): it returns bare `context deadline exceeded`, so the arm fails and the window opens unplaced. Wrong result and the error does not say why, see F1.
9. `awaitParentBeforeLaunch`, the re-`Query` fails (script lock busy): the error goes back to `ArmDesktop` and the caller logs it at `armwindowchild.go:86`. The state is consistent. Correct, though the error does not say it came from the second query (folded into F1).
10. `ArmDesktop`, with `req.Parent` set to `""` on a window that is not the prime: this cannot happen, because `placementRequest` sets parent to `primeName` (`placewindowchild.go:155-157`). No finding.

**Findings**

- **F1. MEDIUM, design.** Location: `internal/kwinplace/arm.go:100`, `awaitParentBeforeLaunch`.
  - Summary: the deadline the wait is given ignores how much of the ctx budget is left. When the first `Query` has used up the budget, the wait runs into the ctx deadline, so the arm fails outright instead of falling back to the stand-in. The error it returns is a bare `context deadline exceeded`, which does not name the parent wait.
  - How it happens: the first `Query` can hold up to `armScriptLockWait` (5s, `arm.go:16`, `arm.go:45`) inside the 7s `ArmVerbBudget` (`child.go:48`, `armwindowchild.go:81`). The wait deadline is then `f.now()+3s`, not clamped to ctx (`arm.go:100`). `awaitParent` returns `ctx.Err()` (`parentwait.go:42-43`), and `arm.go:101-102` returns it unwrapped.
  - Result: the arm fails and the window opens on the active desktop, which is the defect the change exists to remove. The caller's log line at `armwindowchild.go:86` carries only `context deadline exceeded`, which falls short of the doc comment's "the error says why" (`arm.go:32`).
  - Fix: clamp the wait's deadline to the ctx deadline minus room for the follow-up `Query` and `Arm`, so that a short budget falls back to the stand-in. Wrap the errors from the wait and the re-query with the step that failed.
- **F2. MEDIUM, design.** Location: `internal/kwinplace/arm.go:104-106`, `awaitParentBeforeLaunch`'s give-up path.
  - Summary: a wait that gives up returns the snapshot taken before the wait, so the stand-in misses a parent window that appeared during the wait.
  - How it happens: `StandInAnchor`'s first rule is the parent's window as `snap` shows it (`planner.go:60-61`). An unsettled entry usually means the parent's window is opening at that moment. The same function's settled path queries again because "the parent's window may have moved meanwhile" (`arm.go:95`), but the give-up path keeps the stale `snap`.
  - Result: the stand-in falls through to `firstHubHome` or the current desktop (`planner.go:68-71`). The placement after launch then sees the parent's window, plans a different desktop and moves the window after it has shown.
  - Fix: query KWin again on the give-up path as well, within the remaining budget.

**Tool calls:** none. My context already held every definition and caller these traces needed.

**Throwaway repositories:** none created.

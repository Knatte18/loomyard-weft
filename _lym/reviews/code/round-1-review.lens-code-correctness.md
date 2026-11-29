```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the kwinplace parent-wait diff.

**Cases I ran**

- **`awaitParent`, no entry and no places file:** `found` is false and the deadline leaves 180 s, so the absent bound sets the cap. The sleeps run 1 s, 2 s, 4 s, then 3 s, capped by `absentLeft`. The next pass returns "no window of … was recorded within 10s". Correct.
- **`awaitParent`, entry shows up unsettled at 1 s:** `found` is true, so the absent cap stops applying and the wait runs to the parent deadline. Correct.
- **`awaitParent`, entry shows up and settles:** returns nil. Correct.
- **`awaitParent`, ctx cancelled during a sleep:** the next pass reads the file. A settled entry returns nil, and anything else returns `ctx.Err()`. Correct.
- **`awaitParent`, deadline passed while the entry is present or absent:** the `remaining <= 0` check comes first, so it returns the parent-bound reason, which quotes `f.parentWait`. Correct, because the caller always sets the deadline to first wait + `parentWait`.
- **`awaitParent`, entry recorded and then gone after 10 s:** the entry can vanish when the worktree is dropped by `updatePlaces`, when the file can't be read (`ReadPlaces` returns empty), or when an undecodable file is removed by `writePlaces`. With `found` false and `absentLeft <= 0`, it returns at once with "no window … was recorded". That reason is false, because an entry was recorded. Misreported (finding 2).
- **`placeWindow`, `needsAnchor` false at first and then set true under the lock:** `placeLocked` returns true while `parentDeadline` is zero. The loop then sets the deadline, logs and waits. Correct; no wait that is owed gets skipped.
- **`placeWindow`, the wait gives up:** it logs a Warn and sets `parentDeadline = f.now()`. On the next pass `f.now().Before(parentDeadline)` is false: the fake clock reads equal, and real `time.Now` is monotonic and never earlier. So it skips the wait, and `placeLocked` takes the default branch and falls back. Correct; it does not loop.
- **`placeWindow`, give-up and then the parent known under the lock:** `Anchor` returns known, so the window anchors on the parent. Correct.
- **`placeWindow`, ctx ends inside `awaitParent`:** `err != nil && ctx.Err() == nil` is false, so nothing is logged and the deadline is kept. Then `takeLock` returns `ctx.Err()`. Correct, with no misleading give-up line.
- **`placeWindow`, `awaitParent` returns nil but the parent is unsettled again under the lock:** `placeLocked` returns true and the loop waits again within the shared bound. The absent bound restarts per call, which is harmless because the entry is present. Correct.
- **`placeWindow`, `awaitParent` returns nil and the parent settled with an empty `LastDesktop`:** `Anchor` returns ("", true) and `hasDesktop` fails, so it falls back. There is no busy loop. Correct.
- **`placeWindow`, the waiting Info line for an absent parent:** the line logs `until = parentDeadline`, which is 180 s ahead, but this wait ends 10 s later at the absent bound. The trace line is misleading (finding 1).
- **Give-up Warn:** it logs at most once per placement, because the deadline moves to its end. That satisfies the logger's no-Warn-in-a-loop rule. Correct.
- **`Place` after a give-up:** `placeLocked` records the window, settles the entry and runs `afterPlace`. Correct.

**Findings**

1. **LOW, `consistency`, `internal/kwinplace/flow.go:168-169`:** The "waiting for the parent window's place" line logs `until` as the 180 s parent deadline even when the parent has no entry. In that case the wait gives up after the 10 s absent bound (`parentwait.go:48-53`), so the child's trace states the wrong end of the wait in exactly the case the fix targets.
   - Evidence: `flow.go:166-169` and `parentwait.go:33`, `48-54`.
2. **LOW, `design`, `internal/kwinplace/parentwait.go:48-52`:** The absent bound is counted from the call and checked against `found` at the latest read only. An entry that was present and then disappears after 10 s ends the wait at once, and the reason "no window of %q was recorded within 10s" is false. This happens when the file reads as empty because it can't be read or decoded (`places.go:63-68`), or when the entry was dropped.
   - The case is rare: the parent's own later `RecordReport` would recreate the entry. But the reason the trace gives is wrong.
   - Evidence: `parentwait.go:33`, `37`, `48-52`; `places.go:63-72`.

Tool calls: none. My inherited context already held `flow.go`, `parentwait.go`, `places.go`, the planner's `Anchor` and the test harness.

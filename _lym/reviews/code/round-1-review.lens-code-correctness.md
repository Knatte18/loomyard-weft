```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each branch the diff adds or changes, step by step.

**Branches run, case by case**

1. `updatePlaces`, `HomeGone` with `Landed="d1"`, no fallback, no overflow (`cur` p is home d9, key 2, unsettled). The clear sets `Home=""` and `OrderKey=0`, then `rehome` makes d1 the home at key 0. This matches the base code's `(Home=="" || HomeGone)` path. **Correct.**
2. `HomeGone` with `Fallback`, `Landed="d1"`. The clear leaves `Home=""`. `rehome` is skipped, the seen loop skips the placed worktree, and the `sitting` check fails because `Home != "d1"`. The entry ends as `{last: d1, settled}` with no home and key 0. **Correct**, and it matches the summary and the doc.
3. `HomeGone` with `Overflowed`. The planner cannot produce this. `Overflowed` needs `fromHome`, which needs the home to be in `snap.Desktops` (`planner.go:166-167,194`). `HomeGone` is worked out from the same locked `snap` (`flow.go:260,288,365`). If it did occur, the window would be left with no home. **Correct.**
4. `HomeGone` with `Landed=""`. This happens only in off mode with the window on several desktops or on all of them (`flow.go:241,376-377`). A plan with an empty `Target` returns before `record` (`flow.go:274-275`). The base code kept the gone home here; the diff clears home and key and leaves `LastDesktop` alone. **Correct**, and it matches the updatePlaces doc ("forgotten, so a window placed without taking a home is left with none").
5. Off mode with `HomeGone` and `Landed="d2"`. The clear runs, then `rehome` to d2, the same as the base code. **Correct.**
6. `HomeGone=false`: the new `if` is skipped and the condition reduces to `Home==""`, the same as the base code when `HomeGone` is false. **Correct.**
7. `placed.PID != update.PID`, a newer window in the entry. The clear is inside the matching-PID branch, so a newer window's entry is left unchanged, as the doc says. **Correct.**
8. Zero value: `cur` is nil or has no entry, so `placed.PID==0` gets filled. `Home` is already `""`, so the clear changes nothing whether or not `HomeGone` is set. **Correct.**
9. Downstream readers of a cleared home or key, for the summary's claim that placement is unchanged:
   - `Plan`: `indexOf("")` and `indexOf(gone)` both give -1 (`planner.go:166`).
   - `targetOrder`: `entry.Home == target` is false for both "" and a gone id (`planner.go:216`).
   - `needsAnchor`: `hasDesktop("")` and `hasDesktop(gone)` are both false (`flow.go:302`, `snapshot.go:71`).
   - `Anchor` for a child reads `LastDesktop`, never `Home` (`planner.go:51-61`).
   - `rehome` and `renumber` only look at desktops that exist (`places.go:285-318`).

   Nothing reads the cleared values differently, so the claim holds. **Correct.**
10. `Settle` path: a placement that ends without placing, through a warning, a cancel or a window that never appears (`flow.go:132-133`, `places.go:91-107`). It never clears a gone home, so the entry keeps it. This fits the doc.go wording "forgotten once the window is placed", and by item 9 the kept value has no effect. **Correct, not a defect.**

**Findings:** none.

**Tool calls:**
1. Read the `Anchor` and `Snapshot.hasDesktop` definitions (`planner.go:51`, `snapshot.go:71`). The manifest had their call sites but not their bodies, and item 9 depends on what each reads.

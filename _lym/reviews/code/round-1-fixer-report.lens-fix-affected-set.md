```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix change set.

**Findings left unchecked:** F2. Its change is not made, so there is no covered set to check.

**Set coverage**
- **F1:** the generic reader in `TestRecordings_EveryRecordingReads` picks up both new recording directories. Its `neve-apply` prefix rule routes the apply one correctly, and no other consumer lists the recordings.
- **F4:** the new test drives `Plan`. The diff leaves the capacity trim in `gridOrder` and retile unchanged.
- **F5:** `placementRequest` is the only site that sets `ParentTitle`, and the prime, task-under-prime and task-under-beam cases are all asserted.
- **F6:** both one-desktop checks in `StandInAnchor` now have an every-desktop row.
- **F7:** no other site still describes `Fallback` as the current desktop only. `doc.go` and the `PlanInput` and `Placement` docs agree.

**Findings**
- **LOW. `_lym/landing/summary.md`, "The reported layout".** The opening says "KWin's reports of that day are recorded under …", but some bullets below rest on journal lines that neither recording holds.
  - The recordings hold only runs `fdba7f37b488`, `488818c1ef66`, `f62ded807de3` and `702b70de123c`.
  - The 12:31 apply to B4 (run `77cf658e595f`), the absence of any apply between 12:31 and 12:37, and the 12:18 release lines from the window command came from the live journal only.
  - A reader cannot check those claims from the cited directories.
- **LOW. `_lym/landing/summary.md`, "Not covered", second bullet.** "a window placed there closes" does not match what the watch does.
  - `watch.go:37-40` rebuilds the closing window's entry `LastDesktop`, and falls back to the placed desktop only when the entry has taken a newer window or names none.
  - So closing a window that was placed on the desktop and later recorded elsewhere does not rebuild it. Closing a placed window recorded as moved onto it does.

**Tool calls**
- Grep for stand-in and fallback anchor wording (F7 set): my context lacked a repo-wide view of those descriptions.
- Grep for references to the recordings (F1): my context lacked the other consumers.
- Grep for `ParentTitle` and `parentTitle` (F5): my context lacked a repo-wide list of sites.
- Read `internal/kwinplace/doc.go` lines 20-90: my context held only the grep hits from this file.

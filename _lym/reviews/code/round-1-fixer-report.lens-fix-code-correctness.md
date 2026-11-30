```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the fix's changed code and tests for correctness.

no findings

I traced these paths by hand:
- **Recording reader:** `TestRecordings_EveryRecordingReads` sends the new `neve-apply-over-capacity` journal to the apply parser and the new query journal to the query parser.
- **`TestRecordings_PlanPassesADesktopOverCapacity`:** both rows count at least 4 windows on B3 and target B4. The parent's red-check showed both rows fail with the capacity skip disabled.
- **New `TestStandInAnchor` row:** it fails with the one-desktop check removed.
- **`TestPlacementRequest`:** the beam row fails when the prime is titled instead of the parent. All three rows passed on the restored code according to the earlier gate log.
- **`places.go`:** the change is to a comment only.

One limit, not a defect in what the test asserts: `FiveWindows` would still pass if `hubWindowsOn` missed one of the five windows, because 4 still fills the grid. `SixWindows` would still pass if it missed up to two. The test therefore shows the full desktop is skipped, not that every window on it was counted.

Further tool calls: none.

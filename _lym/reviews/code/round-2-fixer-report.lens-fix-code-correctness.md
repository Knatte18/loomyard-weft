```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F1 fix's changed code for correctness (fix-code-correctness lens).

No findings.

What I checked:
- **`landedIntoOwnBeam` with a run of the dobby's own beam:** for run `m1` of beam `b`, `RunParent` returns `"b"`, which equals `geom.Slug`, so `m1` is appended to `LandedSinceDescribe`.
- **A run of a root-driven beam the dobby drives:** for run `r1` of beam `r` under `b`, `RunParent` returns `"r"`. The function answers false, so `r1` counts toward the tidy and is not described.
- **A nested root-driven beam:** a run under a beam inside `r` gets its immediate parent back, which is not `b`, so it is not described either.
- **A parent that does not read:** the function logs one Warn and answers false. The slug is already in `CountedLandings`, so the Warn fires once per landing and the tidy count is never held up.
- **The read under the state lock:** `RunParent` runs inside the `UpdateState` callback. In production it is `parents.Of`, and the same tick's `DobbyLandings` has just resolved the same slug through `DriverOf` → `Of`. The answer is therefore cached, and no fresh git read happens under the lock.
- **Callers of the changed behaviour:** `describes()` now also needs `RunParent`, and it has two callers, `describeStep` and `countLandings`. Production sets `RunParent` in the same `geom.Slug != ""` block as `PullRequestRecorded` (`internal/beamcli/dobbydeps.go:659`), so the prime still describes nothing and a beam dobby still describes its own landings. The two existing test harnesses that wire the describer outside `newDescribeHarness` now set `RunParent` (`describe_test.go:645`, `loop_move_test.go:41`), and the gate passed.
- **The added test:** the fixer's red-check removed the filter, and both rows failed: `IntoDrivenBeam` with `[m1 r1]` against `[m1]`, and `ParentUnreadable` with `[m1 r1]` against `[]`. The test fails with the defect in place.

Tool calls:
1. A grep for `describes()` and `RunParent` across `internal`, to find every caller of the changed predicate and every place the new seam is set. My context did not show a repo-wide list of them.

I created no throwaway repositories.

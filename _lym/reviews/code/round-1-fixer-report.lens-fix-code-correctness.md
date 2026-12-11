```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

Steps I ran:
- **Signature change:** `releaseReplayedRaddleParts` now takes `parent`. The grep shows one definition (`raddlefile.go:297`) and one caller (`replay.go:615`), which passes `parentTasks`. No caller is left broken.
- **Park cleared on the commit side:** the clone clears `Parked` for any slug the parent did not park, so a park the commit adds counts as nothing.
  - A project parked in the parent keeps its park, so `ADraftPartTheCommitFiledUnderAParkOriginLiftedIsReleased` still holds. The parts are in the commit under `proj`, and `proj` is parked in the parent.
  - If the commit's added park does land, `after` is parked and nothing is released.
  - If it does not land, `after` is unparked and the cleared clone shows no earlier park, so no lift is read.
- **Reason changes:** a parent park whose reason the commit changes still counts, since the parent's value is non-empty.
- **Refused-whole commit:** `commit` is only read and `cloneTasks` copies it, so `commitTasks` is unchanged for later use.
- **New row:** `AParkTheCommitAddsThatDoesNotLandReleasesNoDraftPart` builds a hold-refused commit, with origin's `box` hold absent from the parent and the commit writing as `neve`. `proj` is a beam, so the `held_for_beam` check does not block the release, and the row would reach the release path. The fixer's red-check broke the clearing line, and `p1` came out released with a stamp.

Tool calls: one `grep` for `releaseReplayedRaddleParts(` across the worktree, to confirm every caller of the changed signature. No throwaway repository created.

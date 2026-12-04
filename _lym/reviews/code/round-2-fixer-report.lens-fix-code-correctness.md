```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the F1 fix changed (`Parks.Of` without the front-task exemption, and its callers and tests).

**LOW: `Parks.Of` front-branch removal (`internal/boardengine/park.go`) makes a false comment in the adopt fix loop reachable by an ordinary board state, and each such filing uses up a try.**
- `fronttask.File` runs `between`, which is `deps.FixHold(slug, tries+1)` (`internal/adoptcli/fixloop.go:291`), before `deps.Release`. When the beam project is parked, the release is now refused after the try count has already been written.
- The doc comment on `fixFilingError` (`fixloop.go:352-353`) says "The hold stands meanwhile, and its try count is unchanged". That is false on a release error. It was already false for any release failure, but the change makes this one deterministic.
- On each re-run while the project stays parked, `FrontOf` finds the draft and `judgeOwnFix` reads it as halted (a non-empty, non-run status). It is removed, a new one is filed, the try count rises again, and the release is refused again.
- At `TryLimit`, nothing more is filed, so the tries are spent on tasks that never ran.
- The refusal inside the notice says to lift the park, after which "the task is released again". The notice itself says to re-run the adopt check.
- The review's fix named this consequence (release refused, task left draft) but not the spent tries. The `fixFilingError` comment is the stale sibling. Changing when the try is counted would be a behaviour change beyond the finding.

Otherwise no findings:
- `Parks.Of` on `front-fix` (front, no park of its own, project `area` parked) now walks to `area` and returns `"waits for a kernel", "area"`. A front task with no project, or an unparked one, still returns none.
- The other callers (`checkParkedReleases`, the brief listing in `store.go:983`, `DobbyTasks` in `dobbyreads.go:704`, note intake in `dobbyintake.go:131`) take the new result without change. `FileFrontTask` writes through the ordinary write section and leaves the new task a draft, so creating it under a parked project is not refused.
- Both changed assertions failed in the parent's red check with the old branch restored, and the restore left the tree clean.

No throwaway repositories were created.

Tool calls:
1. One Bash read of `FileFrontTask`, the `Parks.Of` callers and the try-count flow in `fixloop.go`. My context showed only part of `fixloop.go`, none of `front.go`, and no caller list for `Parks.Of`.

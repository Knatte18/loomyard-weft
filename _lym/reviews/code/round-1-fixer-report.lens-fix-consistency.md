```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fixer's change set.

1. **LOW**: `internal/hubgeom/areaboot.go`, `areaStanding` now calls `judge.IsAreaHub` (the F2 change).
   - **What is wrong:** that was the last production caller of `areaengine.Proc.IsAreaHub` (`internal/areaengine/inside.go:107`), so the method is now used only by tests. The change description's bullet "`Proc.IsAreaHub` is now a judge used once" and its Cause sentence about `Proc.IsAreaHub` describe a method nothing in production calls.
   - **Evidence:** a grep of `internal`, `cmd` and `docs` finds `Proc{...}.IsAreaHub` calls only at `internal/areaengine/inside_test.go:206` and `:241`. The code-quality rule says to delete what is unused.
   - **Possible change:** delete the method, move those two test calls to `NewAreaJudge().IsAreaHub`, and move the method doc's two guard sentences to `AreaJudge.IsAreaHub`. The guard sentences cover a hub staying an area hub while its process lives, and an unreadable switch counting as on because processes inside can write it. Then update the description bullet to match.

Otherwise the changed text agrees with its surroundings:
- Every `SlackGeometryOf` and `areaStanding` caller passes a judge.
- The survey preamble and the README outcome line say the same thing.
- The description's title, Cause, Change, Tests and Blast radius agree with the code.

The first commit (`79e758294`) keeps its old `Root-Cause:` trailer beside the corrected one in `d21cf46e5`. It cannot be amended, so I do not count it as a finding.

Tool calls:
- One `grep` for `IsAreaHub`, `SlackGeometryOf` and `areaStanding` references across `internal`, `cmd` and `docs`: my context's earlier grep predated the edits and did not cover docs.

I created no throwaway repositories.

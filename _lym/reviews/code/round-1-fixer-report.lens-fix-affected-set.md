```yaml
lens: fix-affected-set
outcome: reported
```

Task: checked the sets behind F2, F3 and F4 (fix-affected-set lens).

Unchecked findings: none. F5 is not a set finding.

1. **LOW**: `contracts/stencils/raddle/raddle-template-agent.md:79`, which the fix left unchanged, is a twin of the routing rule F3 widened.
   - **Summary:** raddle's profile rule says "one that only measures or studies takes `research`" and never names `driver`.
   - **Evidence:** `internal/heddleengine/board-policy.md:47-49` now sends trials, walks and test drives to `driver`. A raddle split with a trial or measurement-run part would still file it on `research`, with the Opus writer.

F2 and F4 have no uncovered member:
- **F2:** the other places that describe the starting profiles already name `driver`: the `lym board profiles` help, the header of `template.yaml` and the `runprofile` docs.
- **F4:** no research-only wording about the bench-pair admission remains in the areas searched.

No throwaway repositories were created.

Extra tool calls:
- grep for lists naming both `docs` and `research`: my context lacked a search for profile lists outside the named files (F2).
- grep for bench, spike and trial routing to a profile: my context lacked a search for this wording outside the board policy (F3).
- grep for research-only and bench-pair wording: the earlier search did not cover all of these files after the edits (F4).
- grep around line 79 of the raddle stencil: my context held only that one line.

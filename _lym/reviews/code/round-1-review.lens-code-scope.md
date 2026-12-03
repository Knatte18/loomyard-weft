```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced the diff's changes to the goal points of the decision record, which has no plan.

**Decisions** (from the board entry under `## Goal`; the record has no `Added after Discussion` entries):
- G1: remove `Fabric.warpWorktreeDirty` from `internal/fabricengine/pull.go`, or give it its first caller. The entry's `## Seen` names the failing `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` complaint at `pull.go:171:18`, and G1 is meant to clear it.

**Changes in the diff:**
- C1: deletes `Fabric.warpWorktreeDirty` and its doc comment (`internal/fabricengine/pull.go`, hunk `@@ -165,17 +165,6 @@`, diff piece 001 lines 9–18). It traces to G1 and takes the removal option.

**Decision → changes:**
- G1 → C1.

**Change → decision:**
- C1 → G1.

The diff contains no other hunk, so it adds no unrequested scope. The commit `c94f7d7c5` carries no `Pattern-Departure:` trailer and needs none.

No forced edit is left out. A repository-wide grep for `warpWorktreeDirty` outside `_lym`, `.lym` and `.scratch` finds only two rows in `docs/research/loom/darn-writer-anatomy-2026-11-08/calls.tsv`. They are recorded grep commands, measurement data, not prose that describes the method. The `fmt` import in `pull.go` is still used, for example at `pull.go:51` and `pull.go:441`, so no import is left dead.

Findings: none.

Tool calls: none. The inherited context held the diff, the decision record, the board entry, the commit log and the reference grep.

Throwaway repositories created: none.

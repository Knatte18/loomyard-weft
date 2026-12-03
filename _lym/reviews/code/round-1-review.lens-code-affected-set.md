```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I checked what it forces outside the lines it touches.

**Affected set per change**

- **New `PhaseDescribe` and the narrowed `PhaseWebster`/`PhaseReview` mapping (timing.go, timingspans.go):**
  - `timingPhases` feeds the markdown run and bucket headers (timingmarkdown.go:54, :63, :103–:128). Covered, since they are derived from the list.
  - `recipePhases` is derived from the table. Covered.
  - `phaseMedians` is generic. Covered.
  - The `reportcli` timing help (`internal/reportcli/timing.go:35-40`) and `reportcli/doc.go:67` name no phases. Covered.
  - `reportengine/doc.go:134-138` is updated. Covered.
  - The `loomRowPhases` and `TestComputeTiming` expectations are updated. Covered.
  - The darn and hardener tables are unchanged, as the summary says. Covered.
- **New wait kind `batch_waiting`:**
  - `timingWaitKinds` feeds `netWaits`, the bucket `Waits` loop (timing.go:488) and the markdown headers (timingmarkdown.go:52, :64, :99, :131). Covered, since they are derived from the list.
  - `reportengine/doc.go:142-147` is updated. Covered.
  - No contract or spec under `contracts/` names the wait kinds; the search found none. Covered.
- **`RunRow.batchWaits` and `readBatchWaits`:** both run-selection paths call it (timing.go:215, :347). Covered.
- **`runplan.ParseState` and `BatchState.WaitsOnParent`:**
  - The `websterengine/waiting.go` `waitsOnParent` now delegates. Covered.
  - The `weaverengine/record.go` and `weaverengine/run.go:449` status checks compare `Status` directly and are untouched. They are not the same predicate, so this is no finding.
  - `pattern/PATTERN-sole-parsers.md` does not list the implementer state file, so the new parser breaks no listed rule.
  - `PATTERN-tolerant-records` allows a read-only decode, and `ParseState` is one. Covered.
- **The "only readers and writers" claim in the `websterengine` and `weaverengine` state.go headers:** both headers are updated, and no other doc repeats the claim (grep). Covered.
- **New `websterengine.StateRel`:** the existing duplicate `weaverengine/active.go:172-174` `websterStateRel` is not folded in. It still builds the same path as `websterengine.DirRel() + "/" + stateFileName`, using Weaver's own constant for Webster's filename. **Not covered** (finding 1).
- **Allowed imports in `seam_enforcement_test.go`:** `runplan`, `websterengine` and `weaverengine` are added. Covered.
- **Declared PATTERN changes:** none are declared, and `PATTERN.md` and `pattern/` are not in the diff. Nothing to land.
- **Commit messages:** neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. The task fixes no bug, and the only loosened figures are the phase expectations that the requested remapping changes. The messages' claims match the diff. Covered.
- **Change description claims:** "the JSON and markdown output gain a `describe` column" holds, since both are derived from `timingPhases`. "An in-flight run whose weaver state stays waiting" matches the test. Covered.

**Findings**

1. **LOW, consistency:** `internal/weaverengine/active.go:172-174`. The diff adds `websterengine.StateRel()` as the one place that names Webster's state file path. The older private `websterStateRel()` in weaverengine still derives the same path a second way, joining `websterengine.DirRel()` with Weaver's own `stateFileName` constant. Two derivations of one path that can go stale break `PATTERN-code-conventions`' named-constants rule (pattern/PATTERN-code-conventions.md:11: "one named constant, declared once and referenced everywhere"). Its callers, `active.go:96` and `:109`, should call `websterengine.StateRel()`, and the private helper should be removed.
   - Evidence: `internal/weaverengine/active.go:172-174` and `internal/websterengine/state.go:71-72` (diff 004).

No throwaway repositories were created.

Tool calls:
1. A grep for `websterStateRel`, other "only readers" claims, tests asserting phase or wait-kind lists, and docs naming phases or kinds. The manifest held `active.go:174` but not that function's callers or the repo-wide assertion and doc search.
2. A grep of `pattern/PATTERN-code-conventions.md` for the named-constant rule. The manifest had not read that background file.

```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the diff through the code-affected-set lens, covering everything outside the changed lines that the diff's changes affect.

**Per change, the affected set:**

- **`StandInAnchor` signature (new `parentTitle` parameter).**
  - The only production caller is `internal/kwinplace/flow.go:329`, which the diff updates.
  - The only test caller is `internal/kwinplace/planner_test.go:126`, also updated.
  - Covered.
- **`Request.ParentTitle` field.**
  - It is read only at `flow.go:329`.
  - Production sets it only in `internal/reedcli/placewindowchild.go:195-203`, which the diff updates.
  - The test harness `flow_test.go:156` leaves it unset, which means no title. That is right for the rows that came before.
  - `RetileRequest` (`internal/reedcli/retile.go:100`) is a separate type with no anchor, so the change does not reach it.
  - Covered.
- **Stand-in anchor behaviour (new title lookup when the parent has no entry).**
  - `internal/kwinplace/doc.go:47-49` is updated in the diff.
  - The `StandInAnchor` doc comment is updated.
  - `internal/kwinplace/places.go:173` (`ReportUpdate.Fallback` doc) is not updated. It still says "anchored on the current desktop", which is now wrong. See F1.
  - A search of `.md`, `.go` and `.yaml` files outside `_lym` and `.lym` found no doc or spec that describes the fallback chain.
- **`placementRequest` builds `ParentTitle` with `boardengine.ConsoleWindowTitle`.**
  - The new import of `boardengine` into `reedcli` is not new to the package: `reedcli/window.go:92` already uses it, so no import-boundary rule changes.
  - The title matches the one the launch sites give the window (`machinecli/start.go:371`, `reedcli/window.go:92`, `ideengine/spawn.go:311`): the same function with the same `primeName`.
  - `TestPlacementRequest` is updated.
  - Covered.
- **Repository rules.**
  - `PATTERN-leaf-packages`: `kwinplace` only gains `strings`.
  - `PATTERN-test-speed`: the changed tests keep their existing `tiergate.Require` tiers (0 in `planner_test`, the flow test's existing tier, 1 in the integration test).
  - `PATTERN-code-conventions`: no new name or path that can go stale is hard-coded in production code.
  - No other entry applies. No PATTERN changes were declared, and none land.
- **Commit messages.** No `Pattern-Departure:` or `Loosened-Check:` trailer in the range, and none needed: no existing assertion is loosened. The `TheCurrentDesktopWithNoEntry` row is renamed and kept as `TheCurrentDesktopWithNoEntryAndNoTitledWindow` with the same inputs and expected value.

**Findings:**

- **F1**
  - Severity: LOW
  - Class: consistency
  - Location: `internal/kwinplace/places.go:173`
  - Summary: The `ReportUpdate.Fallback` doc says the window "was anchored on the current desktop for want of a parent's place". The diff adds another fallback anchor that is not the current desktop: the desktop of the parent's titled window. The comment now misstates when `Fallback` is set. It was already partly stale, since the parent's shown window and its home were stand-ins before this change, but the diff widens the gap and leaves it.
  - Evidence:
    - `internal/kwinplace/places.go:173`
    - `internal/kwinplace/flow.go:329` (`fallback = true` for every `StandInAnchor` result)
    - `internal/kwinplace/planner.go:64-71`

**Tool calls:**

1. Grep for `kwinplace.Request{` constructors and for docs that mention the stand-in anchor, plus a read of the `doc.go` span. My context did not show the other constructors of `Request` or the other docs.
2. Grep for "current desktop" across `.md`, `.go` and `.yaml` files outside the diff, plus a check of the trailers in the range. This looked for docs that describe the fallback chain, which my context lacked.

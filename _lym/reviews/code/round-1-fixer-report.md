---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The newest landing is chosen by a new LandedCost.LandedAt, the settle time, not by At: At is when the work was measured, so a measurement taken earlier and landed later would not count as the newest."
  - id: F5
    disposition: fixed-differently
    reason: "A prime worktree's runs carry no slug (originSlug, internal/gatecli/runparentlock.go:15), so the text adds --slug only when the parent has one and has the reader check the entry's host and start; it also names --host local or --host farm for a CPU time."
  - id: F6
    disposition: fixed-differently
    reason: "The self-check fragment is filled as a marker value, where an include does not expand, so it states a 10 minute timeout in plain words; the plan review rubric and the gate fixer's re-check, which the finding did not list, got the same, and join-parts got the engine block."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed-differently
    reason: "The rule stands once in loom-block-plan-format, not in the self-check fragment: the part writer and the parts chair never render that fragment, and all three plan writers include the block."
  - id: F14
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1, F2, F8**: `planSlotWait` falls back to the default await cap on a zero keep-warm cap.
  The lightweight verbs and `join-parts` share one wait per call through `sharedPlanSlotWait`, and the run's plan gates wait afresh per load.
  `join-parts` runs the full wiring, so it builds its own index.
- **F3**: `counts_source` names each judged count's own measurement.
- **F4**: a count is compared with the landing that landed last on any machine.
- **F5, F10, F14**: the finding names the run's tier, the machine and `--host` for a CPU time, the unmeasured figures by name, and rounded values.
- **F6, F13**: stencils, as the reasons above say.
  One entry of `contracts/stencils/jobtexts_list_test.go` went from 2 to 1, since the gate fixer's plan body now differs from the discussion body in one more line.
- **F7**: the change description says one-way and `gates`; `lym loom validate-description` passes.
- **F9**: a type load that checks no file raises `reference-scan-only`, with a way forward that does not advise a rerun; the pinned spec and the package doc say so.
- **F11, F12**: help line and package doc.

The last full `lym gate test --guards` passed, and so did tier0 and tier1 of `internal/planglyph` and `internal/loomcli` on the final tree.
Tier1 reported `internal/planglyph` past its CPU baseline once in each of two runs, and each re-run came in within it.

### Unverified facts the review named

- F2: no test asserts that `Env.PlanIndex` is the Webster geometry's index, and `armServing` sets `c.location` before wiring.
- F9: how often a real `go list` load ends without type information is still unknown; it was not driven.

### New test

`TestPlanSlotWait_OnAnEngineKeepingNothingWarm` (`internal/loomcli`): no test of the package covered a plan check's wait for a gate slot.
The package's test count was raised with `lym gate baseline raise`, and the change description names the test.

### Red checks

- `TestPlanSlotWait_OnAnEngineKeepingNothingWarm`: with a zero cap passed through, `planSlotWait() = 0s; want 4m10s`.
- `TestGlyphChain_CallerCoverage`, the empty-load row: with the check removed, `reference-scan-only severities = []`.
- `TestPackageBaselines`: with one count's condition taken from another, `CountsSource` mismatched after landings c4 and c5.
- `TestBudgetJudgment`, the climbed-baseline case: with this machine's landing preferred, and again with `At` in place of `LandedAt`, the expected septim figure was missing.
- No test covers the wording changes of F5, F10 and F14, or which wait a wiring passes (F2, and `join-parts` under F8).

## Self-check

- fix-code-correctness, BLOCKING, `join-parts` still waited a cap per part: fixed as proposed.
- fix-code-correctness, LOW, the test does not cover which wait a wiring passes: disputed.
- fix-code-consistency, MEDIUM, the gate fixer's re-check had no timeout: fixed as proposed.
- fix-code-consistency, LOW, the part writer and parts chair were not told to read a passing envelope: fixed with own change, one sentence in the shared block.
- fix-code-consistency, LOW, the pinned spec did not name the empty load: fixed as proposed.
- fix-proposal, LOW, newest landing chosen by measurement time: fixed with own change, `LandedAt`.
- fix-proposal, LOW, the parent-branch run named no `--host` flag: fixed as proposed.
- fix-proposal, LOW, the empty load advised a useless rerun: fixed with own change, its own way forward.

## Disputed

- **fix-code-correctness, LOW (the test does not cover which wait a wiring passes)**, ground: every fix worse.
  The index keeps its loader unexported (`internal/planglyph/index.go:60`), and the wait a wiring passed shows only in the wording of a progress line (`internal/planglyph/typesload.go:104`).
  A test would have to assert that human-read wording, or `planglyph` would have to export an accessor only for the test.

## Deferred

Nothing.

## Handed to the parent

Nothing.

## Rulings

None reached this round.

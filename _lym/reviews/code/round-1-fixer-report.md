---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Lines 713 and 1675 are reworded as proposed. Line 1993's proposed text, `skipped` for every run, is false: internal/shedverbs/step.go:101 leaves the key empty when no AfterStep hook is set, and internal/loomcli/arm.go:501 is the only place that sets one, so a non-loom run's envelope carries no friction key. The line keeps its when-non-empty qualifier and says every loom step reports `skipped`."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- **F1** (fixed differently) — `docs/overview.md`, commits 270ef2adc and e0ce0c5cc.
  The selfreport line now says the command has no automatic caller now that loom's Friction-Reflect row is a stub.
  The friction-note line drops the reflection, saying inherited notes never dirty Preflight.
  The envelope line keeps its when-non-empty qualifier and says every loom step reports `skipped`.
  It does not use the proposed "`skipped` for every run", which the fix-proposal self-check lens showed false for non-loom runs (`internal/shedverbs/step.go:101`, `internal/loomcli/arm.go:501`).
- **F2** (fixed) — `internal/frictionengine/spec_test.go`, commit 3e4067f89.
  `newTestDeps` sets `Timeout: time.Minute`.
  `TestBuildReflectionSpec_SkillsAndParentDirective` asserts Engine (the row's engine), Model `sonnet`, Effort `high`, Timeout, Interactive and ForkSubagents false, Role `friction`, Segment `segmentcolor.Landing`, OutputFiles `[/x/report.md]`, no Requires, and a prompt that names `deps.FrictionDir` and lists `- note-1.md`.
  Red-checked: with `buildReflectionSpec` broken (ModelChoice stripped to its engine, Interactive true, Role, Segment, Timeout, OutputFiles and Requires changed) and `renderNoteList` writing `* `, the tier0 gate ran the test and every new assertion failed in all three rows.
  The breaks were restored and `git diff` was empty afterwards.
- **F3** (fixed) — `internal/preflight/preflight.go:22`, commit cee19c386, sentence replaced as proposed.
- **F4** (fixed) — `contracts/stencils/shed/shed-template-driver.md` `## Filing`, commit e553ee295, line replaced as proposed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: LOW, preflight sibling comments on archives still read true; the lens itself raised no defect — no change, nothing to dispose.
- fix-proposal: MEDIUM, the envelope line's "`skipped` for every run" is false for runs with no AfterStep hook — fixed (commit e0ce0c5cc), turning F1 into fixed-differently.

## Disputed

None.

## Deferred

None.

## Rulings

None.

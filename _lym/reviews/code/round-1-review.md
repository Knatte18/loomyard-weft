---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: docs/overview.md:713
    summary: Two overview lines on the per-run reflection that the stub removes are left stale, though the board entry asks for such lines to be reworded to the stub
    fix: "In docs/overview.md, reword line 713 (selfreport) so it no longer says the friction reflection is the command's only automatic caller. For example: `lym selfreport create` has no automatic caller now that loom's Friction-Reflect row is a stub that reflects nothing, and no Go code files an issue itself. Reword line 1675 so it no longer speaks of the run's reflection. For example: Notes inherited from the fabric it branched from thus never dirty its Preflight. Reword line 1993 as well, since the envelope's `friction` key is now always `skipped`. For example: It also holds the `friction` key, `skipped` for every run, since no run reflects its friction notes."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/frictionengine/spec_test.go#TestBuildReflectionSpec_SkillsAndParentDirective
    summary: Deleting reflect_test.go drops the only assertions on the Spec shape that the kept buildReflectionSpec builds and on the note list it renders, and no Loosened-Check trailer names the drop
    fix: "In internal/frictionengine/spec_test.go (package frictionengine), extend TestBuildReflectionSpec_SkillsAndParentDirective. For the claude rows, assert spec.Engine == \"claude\", spec.Model == \"sonnet\" and spec.Effort == \"high\"; the codex row asserts its own engine. Then assert spec.Timeout equals deps.Timeout (set deps.Timeout to time.Minute in newTestDeps), spec.Interactive and spec.ForkSubagents are false, spec.Role == \"friction\", spec.Segment == segmentcolor.Landing (import internal/segmentcolor), spec.OutputFiles == []string{\"/x/report.md\"} and len(spec.Requires) == 0. Finally assert that spec.Prompt contains deps.FrictionDir and \"- note-1.md\". These are the assertions the deleted TestReflect_OneNote_SpawnsAndArchives held. Unverified: that each assertion fails once the matching field in buildReflectionSpec or renderNoteList is broken."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/preflight/preflight.go:22
    summary: The doc comment of runStateExemptRels still says a reflection moves the notes it covered into a timestamped archive sibling, but this diff removes the only code that did so
    fix: "In internal/preflight/preflight.go, replace line 22 with: Archives that earlier reflections moved covered notes into stay beside it as timestamped siblings. The exemption is still needed for those archives, so change only the sentence."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/shed/shed-template-driver.md:188
    summary: The driver stencil still tells the driver that the run's reflection reads friction_dir and files what it finds, but after this diff no run reflects or files anything
    fix: "In contracts/stencils/shed/shed-template-driver.md, under ## Filing, replace line 188 with: Your notes and repair records in `friction_dir` stay in the run's records. Keep the line above it, You draft and file no issue., unchanged."
---

### [MEDIUM] docs/overview.md still describes the per-run reflection at lines 713 and 1675

**Location:** `docs/overview.md:713`

**Issue:** The board entry says that docs/overview.md's lines on the per-run reflection which this change makes stale are reworded to the stub.
The diff rewords lines 387, 1052 and 1640.
Line 713 still says ``the friction reflection is its only automatic caller`` of `lym selfreport create`, yet after this diff no reflection runs anywhere.
Line 1675 still says inherited notes ``never reach its reflection``, meaning the run's own reflection, which the diff removes.
Line 1993 still describes ``the reflection's `friction` status``, which is now `skipped` for every run.
Both the code-scope lens and the code-affected-set lens raised this; it is kept once.

### [MEDIUM] The Spec-shape assertions on the kept buildReflectionSpec are lost with reflect_test.go

**Location:** `internal/frictionengine/spec_test.go#TestBuildReflectionSpec_SkillsAndParentDirective`

**Issue:** The record keeps `buildReflectionSpec` and `RenderReflectionPrompt` for the dobby part.
The deleted `TestReflect_OneNote_SpawnsAndArchives` asserted the shape of the Spec that `buildReflectionSpec` returns:
engine, model and effort resolution, `Timeout`, `Interactive`, `ForkSubagents`, `Role`, `Segment`, `OutputFiles`, `Requires`, and a prompt that names the friction directory (diff piece 006, lines 213–249).
Other deleted tests asserted that the prompt lists the notes, which is `renderNoteList`'s output.
The new `spec_test.go` keeps only the checks on the parent directive, the edit directive, `PromptEngine`, `ConfigRole` and `Skills`.
`internal/shuttleparity/producers_test.go:623-637` calls only `RenderReflectionPrompt` and builds its own Spec, so nothing else holds these assertions.
Neither commit in the range carries a `Loosened-Check:` trailer.

### [LOW] The preflight exemption comment describes an archive move that no longer happens

**Location:** `internal/preflight/preflight.go:22`

**Issue:** The line reads ``A reflection moves the notes it covered into a timestamped archive sibling.``
This diff deletes `archiveCovered`, the only code that made such a move.
Archives that earlier runs wrote stay in place, so the exemption itself is still right; only the sentence is stale.

### [LOW] The driver stencil promises a reflection that no longer runs

**Location:** `contracts/stencils/shed/shed-template-driver.md:188`

**Issue:** The `## Filing` section tells every loom driver ``The run's reflection reads `friction_dir`, repair records included, and files what it finds.``
After this diff, no run reflects its notes, so a driver reading the stencil is told something false.
The diff changes no stencil, and the dobby part's entry (T13) rewrites only the reflection stencil, so no part of the split covers this line.

## Rejected

- template.yaml `loom.friction` comments and the `FrictionConfig` doc (code-affected-set lens, finding 5): rejected. The dobby part T13 explicitly takes `template.yaml`, `FrictionConfig` and `loom.friction.timeout_min`, and wires the key to its reflection. `loom.friction.model` still gates Tier 2 notes and batten's hand-off. The wording belongs to that part.
- `PATTERN-run-records` background rewording (focus item 2): not this part's. T13's body takes it, and the rule as written ("none is archived before a reflection covers it") still holds, since nothing archives a note now.
- The kept `Shuttle` interface's `Run` and `Attach`, and the `StatusReflected` and `StatusFailed` constants, have no reader in the kept code (focus item 5). The record keeps the status constants for the dobby part, and the board entry removes only the `Deps` that `Reflect` and `archiveCovered` alone read (`ArchivePrefix`, `Clock`), which the diff does. Every remaining `Deps` field is read by `buildReflectionSpec` or `RenderReflectionPrompt`.
- The removed farm-part sentence in `cmd/lym/testonlycode_linux_test.go` (focus item 6): justified. No farm-part entry is left in the allowlist, and the named part `dobby-friction-reflection` exists on the board as T13 and depends on this task.
- The board note (focus item 3): note E2 `drop-friction-reflect-row` exists. It says to drop the row once no hub holds a run whose status names `Friction-Reflect`, or names `Finalize` with it next.
- The loomcli test removals (focus item 7): halt-note writing and the envelope's `friction` key keep their assertions in `halt_test.go`, which gains `Done` rows. The removed tests covered only the deleted reflection, lock and closure.
- The acceptance test `TestFrictionReflect_StubEndsTheRun` (focus item 8) covers both D1 cases with no spawn. Its sibling tests' names and assertions still match the stub. The code-correctness lens found no defect in any changed branch, and `go vet` passes over the changed packages.

```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what calls, reads, asserts or describes it, and checked whether the diff leaves any of that wrong.

**Per change, the set found and whether it is covered**

- **`loomshed.NewFrictionReflect`: new signature, no closure.**
  - Callers: `shedrecipe` `frictionReflectEntry`, `loomrecipe` `shape_test.go` and `loomshed` `frictionreflect_test.go`. Covered.
  - The interrupt-policy comment in `interruptpolicy.go` is covered.
  - The timing-span map in `reportengine/timingspans.go:84,105,120` keeps the name, as the record asks. Covered.
- **`shedrecipe.Env.ReflectFriction` removed.**
  - `envkit.FullEnv`, `shedrecipe/fixture_test.go`, the `battencli/wire_seams_test.go` `intentionallyNil` map and `loomcli/wiring.go` are all covered.
  - A repo-wide search finds no reference left.
- **loomcli `run.go` deleted; `reflectionShuttle` and `rowFrictionStatus` removed.**
  - `arm.go`, `halt.go`, `wiring.go`, `cli.go`, `friction_test.go` and `halt_test.go` are covered.
  - The `registry` and `parentName` fields have other readers (`arbiter.go:156,210`, `start.go:83,104`), so they are not left dead.
- **Envelope `friction` key is always `skipped`.**
  - The doc comments in `arm.go` and `halt.go` and the tests in `halt_test.go` and `cli_test.go` are covered.
  - `cli.go` help (415–430) does not name the friction key. Covered.
  - `docs/overview.md:1993` is not covered (finding 1).
- **`LoomFrictionLock` and `LoomFrictionArchivePrefix` removed.**
  - `pathrules_test.go`, `loomengine/friction_test.go`, `preflight_integration_test.go`, the `frictionDirName` comment and `halt_test.go` are covered.
  - The remaining `friction.lock` hits are the hub friction lock (`lymdirs/dirs.go:149`, `envkit.go:796`), which is a different lock.
  - `docs/research/no-fake-other-modules/loom-landing.md:28` names `reflectionShuttle`, but it is a dated research report, which the rules exempt.
  - The `preflight.go` header is not covered (finding 3).
- **`frictionengine.Reflect`, `archiveCovered`, `Report` and `Clock` removed; `Deps` trimmed.**
  - `deps.go`, `doc.go`, the `seam_enforcement_test.go` allowlist and `shuttleparity/producers_test.go` (`RenderReflectionPrompt` and the producer label) are covered.
  - `testonlycode` allowlist: the three new entries name `dobby-friction-reflection`, which exists on the board as T13 and depends on this task. Covered.
  - The deleted farm-parts sentence: no farm-part entries are left in the allowlist (a search for the farm slugs finds none in `cmd/` or `internal/`). Covered.
  - Tests of the kept `buildReflectionSpec` are not covered (finding 2).
- **Behaviour: no run reflects or archives notes.**
  - `docs/overview.md` 387, 1052 and 1638–1640 are covered.
  - `loomcli/doc.go` and `looparm.go` are covered.
  - `friction/doc.go` ("a later reflection pass") stays true. Covered.
  - `battenshed` `doc.go` and `landfriction.go` describe a reflection outside the run, which is the later part's design. Covered.
  - The `friction-template-reflection.md` stencil names no row, lock or archive. Covered.
  - `docs/overview.md` 713 and 1675 are not covered (finding 1).
  - `shed-template-driver.md:188` is not covered (finding 4).
  - `template.yaml` friction keys and the `FrictionConfig` doc are not covered (finding 5).
- **Rule documents.**
  - `PATTERN-run-records` "none is archived before a reflection covers it" still holds, since nothing archives a note now.
  - The rewording the record's Constraints give belongs to T13, whose body takes it ("pattern/PATTERN-run-records.md says no friction note is deleted before a reflection covers it…").
  - The directive declares no PATTERN changes. Covered.
- **Commit messages and departures.** The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers and needs none, except as finding 2 notes. Covered.
- **Stencil wording.** The diff changes no stencil, so the rule does not apply.

**Findings**

1. **MEDIUM, consistency.** `docs/overview.md:713` (selfreport) still says "the friction reflection is its only automatic caller", and `:1675` still says "Notes inherited … never reach its reflection".
   - Both describe the per-run reflection the stub removes, which the record asks to reword.
   - `:1993` ("It also holds the reflection's `friction` status when non-empty") now always reports `skipped`, and the diff does not say so.
   - Evidence: `docs/overview.md` lines 711–713, 1673–1675 and 1992–1993; the board entry: "docs/overview.md's lines on the per-run reflection that this change makes stale are reworded to the stub."
2. **MEDIUM, design (loosened check).** The deleted `TestReflect_OneNote_SpawnsAndArchives` was the only test of the spec shape that the kept `buildReflectionSpec` produces.
   - It asserted engine, model and effort resolution, `Timeout`, `Interactive` false, `ForkSubagents` false, `Role` "friction", `Segment` Landing, a non-empty `OutputFiles`, no `Requires`, and a prompt naming the friction directory.
   - Other deleted tests asserted that the prompt lists the notes, which covers `renderNoteList`.
   - The new `spec_test.go` keeps only the parent-directive, edit-directive, `PromptEngine`, `ConfigRole` and `Skills` checks. `shuttleparity` builds its own `Spec` and never calls `buildReflectionSpec`.
   - No `Loosened-Check:` trailer names the removal.
   - Evidence: diff 006 lines 213–249 (removed) against 834–880 (kept); `internal/shuttleparity/producers_test.go:623-637`.
   - Fix: add those `Spec` field assertions, and a check that the prompt lists `note-1.md` and the friction directory, to `TestBuildReflectionSpec_SkillsAndParentDirective`.
3. **LOW, consistency.** The header of `internal/preflight/preflight.go` still says "A reflection moves the notes it covered into a timestamped archive sibling."
   - No reflection archives anything any more; only archives from earlier runs remain.
   - Evidence: `internal/preflight/preflight.go` header, line 22.
4. **LOW, consistency.** `contracts/stencils/shed/shed-template-driver.md:188` tells the driver "The run's reflection reads `friction_dir`, repair records included, and files what it finds."
   - After this diff, no run reflects or files anything. The stencil is outside the scope list, so the fix may instead fall to T13.
   - Evidence: `contracts/stencils/shed/shed-template-driver.md:186-188`.
5. **LOW, consistency.** `internal/loomengine/template.yaml:32-33` still describes "the Tier 2 friction-reflection producer", and `timeout_min` as "minutes the friction-reflection agent's shuttle run is allowed to run". The `FrictionConfig` doc at `config.go:496` says the same.
   - With the reflection gone, `loom.friction.timeout_min` has no production reader, only the validation at `config.go:909`. The key is inert until T13 wires it.
   - T13's body takes `template.yaml` and `FrictionConfig`, so the fix may belong there.
   - Evidence: `template.yaml:31-33`; `config.go:496-500`, 909; the earlier `FrictionConfig` readers search.

**Tool calls**
- One grep of the repo for the removed symbols and for "reflect" in `pattern/` and the stencils: my context had no repo-wide search for leftover references.
- One grep of the reflection stencil, the loomshed and reportengine references and the package docs: to check stencil and doc wording one hop beyond the diff.

I created no throwaway repositories.

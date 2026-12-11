```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens (what the changes force outside the lines they touch).

**Per change: the affected set and whether it is covered**

- **`frictionengine` API swap** (`Deps`, `Shuttle`, `buildReflectionSpec` and `RenderReflectionPrompt` replaced by `ReflectionPrompt`, `ReflectionSpec`, `Note`, `ScanRuns`, `ReflectionRole`; `status.go` split out)
  - Production callers: `dobbyengine/reflect.go` (new), and the `loomcli` users of `StatusSkipped` (constant kept). Covered.
  - Test callers: `shuttleparity/producers_test.go` (updated), `spec_test.go` (rewritten). Covered, except that the rewrite drops several assertions (finding 3).
  - Fixtures: `shedfake` doc (updated); the `cmd/lym/testonlycode_linux_test.go` allowlist (entries removed, since the functions now have a production caller). Covered.
  - Docs and stencils: `frictionengine/doc.go`, the `overview.md` frictionengine line. Covered. A grep for `task_slug`, `RenderReflectionPrompt`, `buildReflectionSpec` and `frictionengine.Deps` across `.go`, `.md` and `.yaml` finds no stale reference.
  - Seam allowlist: `frictionengine/seam_enforcement_test.go` (modelspec out, friction in). Covered.
- **Stencil marker set** (`task_slug` gone; `friction_dir` is now the runs directory; `note_list` grouped by slug)
  - Stencil body lines 34–101: Step 1, provenance, quote-from-notes, the tent board-note path, and the missing-report line ("the notes stay for the next reflection") all agree with D4 and D5. The header comment lists no markers. Covered.
- **`friction.NoteExtension` exported**
  - Users: `copy.go`, `frictionengine.ScanRuns`. Covered.
- **New `dobbyengine` seams** (`Deps.FrictionReflect`, `Geometry` fields, `keptReflection`, `exitWorktreeGone`)
  - Wiring: `beamcli/dobbydeps.go` and `dobbyagents.go`. Covered.
  - Geometry: `hubgeom/dobbygeom.go` is the only `Geometry` builder that fills these paths; `beamcli/cli.go` returns only zero values on error. Covered.
  - Allowlist: `dobbyengine/seam_enforcement_test.go`. Covered.
  - Docs: `dobbyengine/doc.go`, the `PrimeTidyShuttle` and `StencilsDir` doc comments, the tick doc, the `exitWorktreeGone` doc. Covered.
  - Two doc comments the new step makes stale: `AgentShuttle` (finding 1) and `Deps.NearestOrch` (finding 2).
- **New `lymdirs` names**
  - `dirs.go` comments; `lymdirs/doc.go` covers them but does not name two constants (finding 4).
  - The `PATTERN-lym-files` background lists the record, retry state and attempt directories. Covered.
- **`loom.friction.reflect_every` key**
  - Code: `keys.go` constant, `ConfigSpec` entry, `LoadConfig` validation with the `FullKeyName` message (follows `PATTERN-config-key-names`).
  - Template default and comment; the `config_test` template default and refusal row.
  - Reader: `beamcli` wiring.
  - No doc outside the template lists the loom friction keys. Covered.
- **`loom.friction.model` and `timeout_min` meaning widened**
  - Template comments updated. `hardencli/cli.go:315` ("turns Tier 2 self-reporting off") stays true, since an empty model turns off both the hand-off and the dobby step. `battenshed/doc.go:149` already describes "a reflection outside the run". Covered.
- **PATTERN backgrounds**
  - `run-records` rewords "archived" to "deleted" and names `CopyNotes` for both kinds of copy; `lym-files` lists the record, retry state and attempt directories. The `PATTERN.md` index lines need no change. The directive declares no PATTERN changes, so nothing is due under "Declared PATTERN changes landed". Covered.
- **Commit messages and departures**
  - Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The message claims (`ScanRuns`, `NoteExtension`, `CopyNotes` into `.lym/beam/friction-reflect/`, the backoff, the clear rules) match the diff.

**Findings**

1. **LOW · consistency** · `internal/dobbyengine/tidy.go:38`
   - The `AgentShuttle` doc still names its users as "the board-tidy agent and the describer agent". The friction reflection agent now runs through it too (`reflect.go` `FrictionReflectDeps.Shuttle`; `beamcli/dobbyagents.go` `dobbyFrictionReflectDeps` uses `runnerAgentShuttle`).
   - This is an enumerated-consumer list the diff extends without updating it.
   - Fix: name the group ("the agents dobby spawns").
2. **LOW · consistency** · `internal/dobbyengine/loop.go:201`
   - The `Deps.NearestOrch` doc says it names "the tidy agent's parent directive". `prepareReflection` (`reflect.go`, the `d.deps.NearestOrch()` call) now reads it for the reflection agent's parent directive too.
   - The diff updated the `StencilsDir` doc beside it but left this one.
3. **MEDIUM · consistency** (loosened check) · `internal/frictionengine/spec_test.go`, `TestReflectionPromptAndSpec`
   - The rewrite drops three assertions the base test held:
     - `len(spec.Skills) != 0` (no inline skills),
     - `len(spec.Requires) != 0` (no requires),
     - the no-parent case's absence of "Your parent is".
   - No other test holds them on the production spec. `shuttleparity`'s `buildReflection` builds its own spec through `promptSpec` rather than calling `ReflectionSpec`.
   - No `Loosened-Check:` trailer names them (`git log` of the range shows none).
   - Fix: restore the three assertions on `ReflectionSpec`'s output and on the NoParent prompt.
4. **NIT · consistency** · `internal/lymdirs/doc.go:29`
   - The new line describes "the covered-notes record and the retry state" without naming `HubFrictionRecordName` or `HubFrictionRetryName`. Every other line of that doc opens with the constant it describes, and `FrictionReflectDirName` on the next line does too.

No throwaway repositories created.

Tool calls:
1. Grep across `.go`, `.md` and `.yaml` for stale `task_slug`, removed `frictionengine` symbols and old friction-key or "archived" wording, plus the stencil header: needed to find references to the removed API outside the diff.
2. Grep of the stencil body, `lymdirs` tests, `dobbyengine.Geometry` builders, PATTERN-wording tests and the `battenshed` doc: needed for marker use, other geometry builders, and any test pinning the PATTERN text.
3. Read of stencil lines 88–104, the `dobbyengine` seam allowlist header, and grep for the `NearestOrch` and `AgentShuttle` doc lines: needed for the note-list section wording and the exact stale doc lines.

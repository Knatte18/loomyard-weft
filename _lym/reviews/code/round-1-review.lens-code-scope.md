```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points. The answer key is the decision record alone: there is no `_lym/plan` and no `Added after Discussion` entries.

**Per change: the goal point it traces to**

- C1 `internal/dobbyengine/reflect.go` (new): the reflection step, the lock taken without waiting, the record and retry state through `internal/state`, settling as `settleTidy` does with `agentDeadline`, the strand stopped on a failed update, the gone or stale record cleared, the backoff, and the copy once per slug with `CopyNotes(..., nil, nil)`. Traces to G2–G7 and D4.
- C2 `loop.go`, the tick call beside `tidyStep`: traces to G2. `keptReflection` and the stop in `exitWorktreeGone`: G8. The `worktreeRootGone` helper is forced by G7. The doc edits to `PrimeTidyShuttle`, `StencilsDir` and the tick are forced.
- C3 the dobbyengine `geometry.go` fields, `hubgeom/dobbygeom.go`, `lymdirs/dirs.go` and `lymdirs/doc.go`: trace to G9.
- C4 the dobbyengine `seam_enforcement_test.go` allowlist: G9 asks for it.
- C5 beamcli `dobbyagents.go` and `dobbydeps.go`: trace to G10.
- C6 loomengine `config.go`, `keys.go`, `template.yaml` and `config_test.go`: trace to G11. The reworded `friction.model` and `timeout_min` comments are forced, because those keys' uses changed.
- C7 frictionengine `ScanRuns` with `Note`, the grouped `renderNoteList` and `ReflectionPrompt` with `PromptInput`: trace to G12.
- C8 frictionengine `ReflectionSpec` drops `RowName` and `TaskSlug`, sets `ConfigRole: RoleFriction` and takes the parent from `NearestOrch`: traces to G13.
  - Segment moves from `Landing` to `Coordinator`: forced, since the agent no longer runs in a run's landing.
  - `ReflectionRole` is exported: forced by its use in the shuttleparity test.
- C9 `deps.go` deleted and `status.go` added: forced by G13's removal of the single-run seam. The statuses keep their `loomcli` callers.
- C10 the frictionengine `doc.go` and `seam_enforcement_test.go` changes: forced by C7–C9.
- C11 `friction/copy.go` exports `NoteExtension`: forced by C7, so the scan and `CopyNotes` agree on what a note is (G12, skipping temp names).
- C12 `cmd/lym/testonlycode_linux_test.go` drops three allowlist entries: forced, because those functions are renamed or now have a production caller.
- C13 `shuttleparity/producers_test.go`: forced by the C7 and C8 renames.
- C14 the doc line in `testkit/shedfake/shedfake.go`: forced by the removal of `frictionengine.Shuttle`.
- C15 `contracts/stencils/friction/friction-template-reflection.md`: traces to G14 (D5).
- C16 `pattern/PATTERN-run-records.md`: traces to G15. `pattern/PATTERN-lym-files.md`: traces to G16.
- C17 `docs/overview.md`:
  - The frictionengine line and the dobby reflection paragraphs trace to G17.
  - The dobbyengine line, selfreport, retro, the halt and envelope lines, and the Land line are forced, because the change makes them stale.
- C18 `dobbyengine/doc.go` reflection section: forced documentation of C1.
- C19 `reflect_test.go`: the record's acceptance-criterion test for G2–G8.

**Per goal point: the changes that build it**

- G1, the hub friction constant, layout, lock, `CopyNotes` and its temp-name test: the entry takes these from friction-handoff-close-window, and they exist at the base. `lymdirs` already holds the constants, and `internal/friction/copy_test.go:97` holds `TestIsCopyTempName`. C1 and C3 use them, and the entry asks this diff to build none of them.
- G2 C1, C2, C19
- G3 C1
- G4 C1
- G5 C1
- G6 C1
- G7 C1, C2
- G8 C2
- G9 C3, C4
- G10 C5
- G11 C6
- G12 C7, C11
- G13 C8
- G14 C15
- G15 C16
- G16 C16 (the hub friction directory was listed already; the record, retry state and attempt directories are added)
- G17 C17

**Findings**

None. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

Tool calls:
1. A grep of `internal/friction/*_test.go`, the decision record and `_lym/plan`. My context had not confirmed that G1's temp-name test exists at the base, nor that there are no `Added after Discussion` entries and no plan.

I created no throwaway repositories.

```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points of the decision record (code-scope lens).

**Decisions.** The record has no plan and no `Added after Discussion` entries, so the two goal points under `## Goal` → `## Fixes` are the decisions:

- **D1:** a park at Dependency-Await is an expected state. Batten yields on it rather than failing, and the dobby neither raises it as a halt nor chases it.
- **D2:** a format slip in the piecer's verdict file never falls through to the orch. The record offers two ways: quote or block-scalar the free-text fields the piecer writes, or have the reader say which field failed.

**Per change**

- **C1: new `parked` refusal kind on start and resume.** `internal/shedrun/paths.go` adds `StartParkedKind`, `internal/loomcli/ownercheck.go` emits it from `refuseByAct`, and `internal/loomcli/doc.go` documents it. Traces to D1: batten can only tell a park apart from a failed spawn by the kind.
- **C2: `childSpawnError` maps the kind to `ErrChildParked`.** Sites: `internal/battencli/childspawnerror.go` and `internal/battenshed/deps.go`. Traces to D1.
- **C3: InnerRun yields on `ErrChildParked`.** It records no spawn and writes the park as its wait reason. Sites: `innerrun.go`, `spawnWaits` in `innerrun_spawnconfirm.go`, and the `battenshed/doc.go` paragraph. Traces to D1 ("Batten yields on it rather than failing").
  - The `cmd/lym/filelength_test.go` ratchet change (1275 → 1273) is forced by C3.
- **C4: tests for C1–C3.** A `parked` row in `TestChildSpawnError` (`internal/battencli/wire_test.go`), a parked-child row in `TestInnerRun_SpawnsUntilASpawnIsConfirmed` (`internal/battenshed/innerrun_test.go`), and the refusal-kind check in `resumeParkedPass` (`internal/loomcli/parkedrun_integration_test.go`). Forced by C1–C3.
- **C5: lenient verdict reader.** `parsePiecerVerdict` is added in `internal/dobbyengine/piecer.go` and called from `readPiecerVerdict`. The `dobbyengine/doc.go` bullet and a `TestPiecer_RunNotice` row (`internal/dobbyengine/piecer_test.go`) come with it. Traces to D2.

No hunk is left without a decision: there is no unrequested scope.

**Per decision**

- **D1, batten half:** built by C1, C2 and C3, with C4 as their tests.
- **D1, dobby half ("neither raises it as a halt nor chases it"):** no dobby code changes. I accept that as built:
  - The halt that was chased was batten's own Run-Shed failure, and C3 removes it.
  - The dobby already skips parked runs in its run notices (`internal/dobbyengine/runnotice.go:215`) and its stall chases (`internal/dobbyengine/knockoff.go:314-315`).
- **D2:** built by C5, but by a third route rather than either of the two the record names (finding 1).

**Findings**

1. **LOW · class `scope` · `internal/dobbyengine/piecer.go:489-521` (`parsePiecerVerdict`)**
   - **Summary:** D2 is met by neither of the routes the record names.
     - The piecer's stencil (`contracts/stencils/beam/beam-template-piecer.md`, "## The verdict") still asks only for "YAML with these keys"; it asks for no quoting or block scalar.
     - The reader does not name a failed field when YAML fails. When no line opens with a key it returns the bare YAML error, which `settlePiecer` (`internal/dobbyengine/piecer.go:447-449`) still hands to the orch as "the piecer's verdict does not read: …".
   - **Evidence:** the record's own wording is "Quote or block-scalar the free-text fields the piecer writes, or have its reader say which field failed". The summary's "Design decisions" (`_lym/landing/summary.md:46-47`) explains why the stencil was left alone, but no ruling or added entry records that choice.
   - **Fix:** either make the YAML-failure path name the field it could not read, or add one stencil line asking for `why` and `question` to be quoted or block-scalar.

No tool calls made; my context already held every file this lens needed. No throwaway repository created.

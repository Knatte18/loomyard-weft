```yaml
lens: code-affected-set
outcome: reported
```

Task: review everything the diff's changes force outside the lines it touches (lens code-affected-set).

**Affected set, per change**

1. New reinterpretation `drift-skip-file-retired` on the drift row (`internal/configreg/configreg.go:171`)
   - Covered, generic over the registry:
     - `applyReinterpretations`, the marker snapshot in `internal/hubreconcile/walk.go` and `MarkReinterpretationsOnFirstWrite`;
     - the marker loops in `ensure_integration_test.go:1348` and `clonereinterpret_integration_test.go:46`.
   - Covered: the per-row registration test, added in the same form as the orch and loom rows.
   - Covered: `internal/configreg/doc.go` and `internal/hubreconcile/doc.go` describe the mechanism and need no drift row.
2. Rewritten commands in the hub's `drift.yaml`
   - Covered, readers unchanged: `LoadConfig`, `decodeStep`, `CheckRetiredPlaceholders`, `renderCommand`. `{baseline_dir}` is never part of a match, so the load check still holds.
   - Covered: the refusal and its tests (`capture_test.go`, `compare_test.go`, `config_test.go`) are unchanged, as the goal asks.
   - Covered: the comment at `config.go:372`, "a leftover the reconcile could not remove", is true again with this change.
3. New orch message, the flagged line
   - Not covered: its command against the `--set` contract (finding 1).
   - Not covered: its claim against when a run is refused (finding 2).
4. Docs and rules
   - Covered: `internal/driftengine/doc.go`.
   - Covered: the trial report's preamble and its index entry agree, as `PATTERN-research-preamble` asks.
   - Covered: `PATTERN-config-layers` asks for a registered reinterpretation, and needs no text change.
   - No stencil or spec mentions the placeholder, and no PATTERN change is declared.
5. Commit message
   - Not covered: the `Root-Cause:` trailer against the history (finding 3).

**Findings**

1. **MEDIUM, design**, `internal/driftengine/reinterpret.go:70-73`
   - Summary: the flagged line's way forward, `lym config drift --set '<step>={command: ..., timeout_min: N}'`, replaces the whole step. An orch that follows it literally drops the step's `dir` and `env`.
   - Evidence: the `ConfigSpec` doc in `internal/driftengine/config.go` says `--set` "writes a step whole" and also reaches one key inside a step. `template.yaml` says "once declared, change one key alone". A flagged step is always declared already.
   - Fix: name the one-key form, `--set '<step>.command=...'`.
2. **LOW, consistency**, `internal/driftengine/reinterpret.go:71`
   - Summary: the flagged line says "so every drift run is refused" for either step. That is false for `drift.compare` under `diff: lines`, the template default, and for any step while drift is disabled.
   - Evidence: `CheckRetiredPlaceholders` in `internal/driftengine/config.go` returns nil when drift is disabled and checks the compare only under `DiffCommand`. `config_test.go:238` and `:246` hold these cases. The function doc at `reinterpret.go:40` makes the same overclaim.
   - Fix: say that a run which executes the command is refused.
3. **MEDIUM, consistency**, the `Root-Cause:` trailer of commit `636986c47`
   - Summary: the trailer blames the deletion of the drift migration "that did" remove `{skip_file}`. That migration never removed the form the task reports, `--skip-file {skip_file}`.
   - Evidence: in `3d3b48127^`, `internal/driftengine/diffmode.go:38` matches only `-e` and `--env` assignments, and line 150 flags any command still holding the placeholder. The C# hub's command would have been flagged, not repaired, even with the migration in place.
   - `_lym/landing/summary.md` repeats the claim: "The drift migration that once removed such arguments was deleted".
   - Fix: a new commit with a corrected trailer (no amend), and a corrected sentence in the change description. The cause is that no reconcile step ever removed a long option's `{skip_file}` value, and the one that removed the variable form was deleted.

**Tool calls (3)**

1. A search for "reinterpret" and drift capture text across docs, contracts and stencils, since the manifest searched only for the placeholder's own name.
2. `internal/driftengine/doc.go` lines 1-120, and a search for where sibling reinterpretation IDs are recorded. My context held only the changed hunk and no list of such places.
3. The research index entries around the changed one, the report's preamble and its log, and leftover-related comments in the drift, preflight and config CLI packages. My context held only the diff hunks of these.

I created no throwaway repository.

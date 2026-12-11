```yaml
lens: code-scope
outcome: reported
```

I reviewed the code-scope lens: I traced each change in the diff to the goal points of the board entry and looked for goal points that no change builds.

**Decisions.** The record's `## Decisions` section is empty and it has no `Added after Discussion` entries, so the answer key is the goal points under `## Goal`:
- G1: run the `cmd/lym` and `internal/pattern` guard tests once the writer is done, before Code-Review, whatever the diff.
- G2: hand a guard failure to a gate fixer session, never back to the writer.
- G3: Finalize keeps running every tier on the whole tree; the change adds an early pass and narrows nothing.
- G4: reuse the gate fixer darn already runs.

**Per change:**
- C1, the guard pass in `internal/gatefixer/rowgate.go` (`RowFixer.Guards`/`GuardsNote`, `guarded`, the `spawnFixer` split) and its `doc.go` paragraph: builds G2 and G4.
- C2, the `guards` key in `internal/shedrecipe/entries_gatefixer.go` (`splitGateFixer`, `applyGateFixer`, `resolveGuardsGate`), plus `Env.GuardCommand` in `recipe.go` and the `doc.go` note: builds G1 and G4.
- C3, the `internal/loomcli` wiring (`guardCallSource` in `roundgate.go`, `GuardCommand` in `wiring.go`, `guardsNoteFormat` and the seam pass-through in `gatefixer.go`): builds G1 and G2.
- C4, `guards: darn-guards` on Darn-Write's verify element in `contracts/recipes/darn-recipe.yaml`, with its comment: builds G1.
- C5, the comment line on the optional `darn-guards` key in `internal/gateslot/template.yaml`: forced by C2, C3 and C4 (a doc).
- C6, the 26 `cmd/lym` markers changed from `parent-align finalize` to `darn-guards parent-align finalize`: builds G1. Keeping both landing keys keeps G3.
- C7, the new markers on `TestCLIForm_EveryCommand` (`cmd/lym/clitree_test.go:321`) and `TestOverview_RealFilePassesCheck` (`internal/pattern/overview_test.go:15`): builds G1, but goes against G3 (finding 1).
- C8, the new rows in `internal/gatefixer/rowgate_test.go` and `internal/shedrecipe/entries_gatefixer_test.go`: forced by C1 and C2 (tests).

**Per decision:**
- G1: built by C2, C3, C4, C6 and C7. C7 covers only part of `internal/pattern`.
- G2: built by C1 and C3.
- G3: kept by C6. C7 breaks it (finding 1).
- G4: built by C1 and C2, which reuse the existing `WrapRowGate` fixer and its budget.

**Findings:**

1. BLOCKING, scope. Location: `cmd/lym/clitree_test.go:321` and `internal/pattern/overview_test.go:15`.
   - Summary: before this diff both tests were unmarked. They ran at every gate key whose call reached their package: card, batch, webster, webster-fix, darn-write, code-burler-fix, harden-*, pr-review and adopt. The new `//lym:only darn-guards parent-align finalize` marker holds them back at every one of those keys. That narrows the task gates and the adopt gate, which G3 rules out ("it narrows nothing").
   - Evidence:
     - `internal/gatecore/marked.go:74-77`: a marked test whose marker lacks the call's key is held back.
     - Base versions of the two test files: no marker.
     - `pattern/PATTERN-test-speed.md:170`: every other key's call skips a marked test.

2. LOW, scope. Location: the `internal/pattern` part of G1.
   - Summary: G1 names the `internal/pattern` guard tests. The diff puts only `TestOverview_RealFilePassesCheck` into the guard pass. The package holds no `//lym:guard` test, and its other repository-reading check, `TestLeafInvariant_AllowlistOnly`, only scans `internal/pattern`'s own imports, so it stays with the package's own gates. This matches the study's list of failing tests. I raise it only so the handler can confirm that reading of the goal; no code change follows from it if they do.
   - Evidence:
     - `internal/pattern/leaf_enforcement_test.go:24-27`: the test scans only its own package's imports.
     - A grep of `internal/pattern` for `lym:guard` found nothing.

No change traces to no decision; C5 and C8 are forced edits. No commit carries a `Pattern-Departure:` trailer.

I created no throwaway repositories.

Tool call: one grep of `internal/pattern` for `//lym:guard`, plus a read of `leaf_enforcement_test.go`, to find which `internal/pattern` tests count as guards. My context listed the test names but not their markers or bodies.

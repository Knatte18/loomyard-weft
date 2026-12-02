```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points and checked whether each goal point is built.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries, so the goal points come from the board entry's `## Idea`:
- **G1:** add a row-name field to `shuttleengine.Spec`.
- **G2:** fill it wherever a run spawns a producer, perch or fixer: seatengine, the darn, drift, landing, loom and shed adapters, the gate fixer, the tackler and webster.
- **G3:** `sessionKind` returns the row name first, then `orch` for an orch, then the role.
- **G4:** the docs that say "row name" then hold. No doc edit is asked for.

**Per change:**
- **C1** `internal/shuttleengine/spec.go` `Spec.RowName` → G1.
- **C2** the `sessionKind` signature and order in `claudeengine/statusline.go`, plus its two callers in `claudeengine.go` and `command.go` (`OpenLaunch` passes "") → G3. The caller edits are forced by the signature change.
- **C3** `claudeengine/statusline_test.go` → forced by C2.
- **C4** `seatengine` `Table.RowName` and `seatSpec` copying it → G2 (seatengine).
- **C5** `shedadapters/multillm.go` `table.RowName = p.name`, plus the `multillm_test.go` update → G2 (darn, drift, loom and shed-adapter rows built through the multi-LLM producer). The test edit is forced.
- **C6** `landingshed` `fixerrun.go`, `fixreview.go` and `aheadalign.go` set `table.RowName` → G2 (landing).
- **C7** `burlerengine` `RunOpts.RowName`, the review and fix tables, and `shedadapters` `burlerreview.go` and `burlerfix.go` → G2 (shed adapters).
- **C8** `shedadapters` `bouncer.go` and `bouncerverify.go`: `RowName: b.cfg.Name` and the `BouncerConfig.Name` doc → G2 (shed adapters). The doc edit is forced by the new use of `Name`.
- **C9** `sheddriver/tackler.go` `spec.RowName = c.status.CurrentProducer` → G2 (tackler).
- **C10** `gatefixer.Spec.RowName`, its pass-through in `SpawnOrAttach`, and `loomcli/gatefixer.go` `RowName: req.Row` → G2 (gate fixer).
- **C11** `weaverengine` `RunDeps.RowName`, `attemptLaunch` / `attemptSpec`, the verify `fixerSpec`, and `shedadapters/weaver.go` → G2 (loom and shed adapters).
- **C12** `websterengine` `RunDeps.RowName`, the Master spec, `State.MasterRow`, the recover-batch, plan-fixer and verify-fixer specs, and `shedadapters/webster.go` → G2 (webster).
- **C13** commit 6e1a2a2 wraps a doc-comment line → forced by C2.

No change lacks a goal point to trace to, and no `Pattern-Departure:` trailer is needed.

**Per decision:**
- **G1:** C1.
- **G2:** C4–C12, built only in part. See finding 1.
- **G3:** C2 and C3.
- **G4:** no edit required. The existing doc texts already say "row name": `claudecli/cli.go:245`, `claudeengine/doc.go:167` and `sessionledger.go:47`.

**Findings:**

1. **MEDIUM, class `scope`.** G2 is only partly built: three spawn sites where a recipe row starts a session leave `RowName` unset, so those sessions still record their role as their kind.
   - **PR-Review session** (landing): `internal/landingshed/prsession.go:156-166` builds the spec without `RowName`, yet the producer carries the row name. `internal/shedrecipe/entries_prreview.go:29` calls `landingshed.NewPRReview(row.Name, deps)`, so `p.name` is available.
   - **Merge conflict resolver** (landing, a fixer session started inside the Parent-Align, Parent-Merge and Finalize rows): `internal/mergeresolve/spec.go:217-228` (`buildConflictSpec`) has no `RowName`. Its callers are `internal/landingshed/parentalign.go:181`, `parentmerge.go:72` and `finalize.go:1663`, all through `landingshed/deps.go:41`.
   - **Friction reflection** (loom, the row built by `loomshed.NewFrictionReflect(row.Name, …)` at `internal/shedrecipe/entries_simple.go:112`): `internal/frictionengine/spec.go:361-372` (`buildReflectionSpec`) has no `RowName`.

   The change description's list of sessions that keep their role (`_lym/landing/summary.md`, `## Design decisions`) names none of these three, so the gap is not a deliberate choice it records.
   - **Fix:** thread the row name into each spec. For PR-Review, set `RowName: p.name`. For the conflict resolver, pass the calling row's name through `mergeresolve.Deps` or the `Resolve` call. For friction reflection, pass the row name through `frictionengine.Deps` from `loomshed.NewFrictionReflect`.

No other scope findings. The arbiter, driver, detached card fixer, dobby, intake and operator sessions are not spawned as a row's producer, perch or fixer, and the entry does not list them.

Tool calls: none. No throwaway repositories were created.

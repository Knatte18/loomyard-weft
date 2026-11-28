```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points and the record's Added after Discussion entries.

**Per change**

- **C1** `internal/loomrecipe/recipekeys.go`, `recipekeys_test.go`: `NeedsStoredRecord`, `NoStoredRecordRefusal`, `TestNeedsStoredRecord`. Traces to G3 (the predicate), G4 (the message, filled from `shedrun.RecipeJacquard`) and G9 (the exported signature).
- **C2** `internal/loomcli/decision.go`, `decision_test.go`, `doc.go` paragraph at lines 56–57: the `recordRow` seam, `entryRecordRow`, the four `decisionWay*` functions, the `recordWritePending(currentRow, recordRow)` signature, the help-text and doc edits, and the new refusal rows plus `TestEntryRecordRow`. Traces to G2.
  - Changing "read the darn run's decision record" to "read the run's decision record" is forced by C2, because the path now serves jacquard too.
- **C3** `internal/battencli/startguard.go`, `cli.go` doc, `startguard_test.go`, `startguard_integration_test.go`: the `StoredRecord` seam, `readStoredRecordStartRefusal` and `storedRecordStartRefusal`, and the refuse-order block after Raddle. Traces to G5.
  - Renaming `raddleRefusal` to `startRefusal` and extracting `entryRecordStored` are forced by C3: both checks share the refusal type and the reading D5 requires.
  - The `childRecipeSupported` pass-through is forced by C3, because `NeedsStoredRecord` refuses an unknown recipe.
- **C4** `internal/loomcli/sharedbootstrap.go` Step 1c, `refuseMissingStoredRecord`, `noStoredRecordStartRefusal`, the `doc.go` paragraph at lines 88–92, `TestNoStoredRecordStartRefusal`, and `TestLoomStart_JudgesAStoredRecordOnAFirstStartOnly`. Traces to G6 (status-file stat before `loomshed.Seed`, two-case way forward keeping driver and parent) and G7 (resume and re-run over an existing status file pass).
- **C5** `internal/loomcli/jacquardrecord_integration_test.go`:
  - `TestRecordSeedStuck_RecoveriesMoveTheRunOntoDiscussion` traces to G2's tier-1 tests of Record-Seed's ways forward and the Delivers clause.
  - `TestDecisionAdd_JacquardRunTakesTheRecordSeedPath` traces to G2 and the Delivers clause "takes the RecordWrite path before and after Record-Seed".

No change lacks a trace, and no commit carries a `Pattern-Departure:` trailer.

**Per decision**

- **G1** "Takes: RecordSeed engine, Record-Seed row, RecordEngine, batten admission": inputs from earlier tasks, already present (`shedrecipe/registry.go:29,69`, `recipekeys.go:158`, `battencli/wire.go:610`). The entry does not ask this task to build them.
- **G2** D4 decision-verb steps and the tier-1 tests of Record-Seed's ways forward: built by C2 and C5, partly. See F1.
- **G3** predicate: C1.
- **G4** message from `shedrun.RecipeJacquard`: C1, used by C3 and C4.
- **G5** batten start guard beside raddle's check, tapestry upsert way forward, done slug refused first: C3. The check runs only when `!found`, so a done slug meets `doneSlugRefusal` (`arm.go:535`/`700`) first.
- **G6** first loom start: C4.
- **G7** resume and re-run pass: C4, via the stat guard at `sharedbootstrap.go:277`.
- **G8** batten gains no motif-run clear: no change adds one, so it holds.
- **G9** Exports `NeedsStoredRecord(recipe string) (bool, error)`: C1, signature matches.
- **Added (arbiter)** jacquard stays one recipe, no plan/build split: the diff adds no recipe, pair handover or teardown skip, so it holds.
- **Added (arbiter)** and **Added (parent)** jacq nickname written after landing: no file of the diff writes `heddle.json` or a nickname, so it holds.
- **Added (parent)** no motif-run clear: holds, same as G8.

**Findings**

- **F1 — MEDIUM, class `scope`.** Location: `internal/loomcli/jacquardrecord_integration_test.go:593-658`.
  - Summary: G2's tier-1 tests of Record-Seed's ways forward do not run the recoveries end to end, though the entry's Delivers clause says they "work end to end".
  - Both subtests stop at the row after `goto` / `start` and never drive `lym loom resume`. The test's doc says so at line 597, and so does `_lym/landing/summary.md` (lines 41–44).
  - The Stuck reason's batten-pair case (`loomshed/recordseed.go:91-93`: `lym batten cancel --remove`, upsert, set-status, `lym batten run`) is never reached by any test.
  - Evidence: board entry body, Delivers line ("the Record-Seed Stuck recoveries for tapestry and for a re-seeded jacquard run work end to end"); `jacquardrecord_integration_test.go:597`, `:623`, `:656`.

Tool calls: none; the inherited context held everything this lens needed.

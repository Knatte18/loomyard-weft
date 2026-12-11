```yaml
lens: affected-set
outcome: reported
```

Lens affected-set: for each change a card makes, I listed what reads it and which cards cover it.

**Per change, the set found and the cards that cover it**

1. **`stopclass.Decide` takes a reading.**
   - Set: every production site (35 sites in 11 packages, from the pre-read grep), `stopclass_test.go`, and `autonomyengine/item_test.go` (`TestDisposition_ByKindAndLevel`).
   - Covered by card 4 in full.
2. **`hubgeom.AutonomyWithRefusal` / `AutonomyWithRefusalFromBoard` return a reading.**
   - Set: `autonomyReader`, `setAutonomy` (two calls), `readAutonomy`, `readLevel`, `readLevelInTick`, `dobbyAutonomy`, `driverDepsFor`, `loomCLI.wire`, `goDriverDepsFor`, `circlingState.preRun`, and `hubgeom/autonomy_integration_test.go` (`TestAutonomy` is the only test function in that file).
   - Covered by card 7 in full.
3. **The re-typed seams.**
   - `sheddriver.Deps.Autonomy`: fakes in `TestGoDriver_Settle` and `driveHaltRun`.
   - `autonomyengine.Deps.Level`: fakes in `moduleWorld.newModule`, `TestModule_HoldsARoundTheTableHoldsAtFull` and `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull`.
   - `circlingDeps.autonomy`: `circlingFake.deps`.
   - Covered by card 7 in full.
4. **`arbiterstop.RoundHeld` takes a reading.**
   - Set: `heldRoundReading`, `TestRoundHeld`, and the `HeldRound` closure inside `TestModule_HoldsARoundTheTableHoldsAtFull` (`internal/autonomyengine/held_test.go:64-66`).
   - Card 7 covers the signature change.
   - Card 8 covers the held verdict for `TestRoundHeld` but only partly for `held_test.go`: see finding 2.
5. **The `FullAutonomy` hook splits in two.**
   - Set: `BouncerConfig`, `shedrecipe.Env`, `bouncerEntry`, `loomCLI.wire`, `envkit.FullEnv`, battencli `intentionallyNil`, `wiring_test.go:259`, `TestBouncer_AutoAccept`, `TestBouncer_HardCapAwaitsOperator`, and the doc comments in `bouncer.go`, `shedadapters/doc.go:187` and `shedrecipe/recipe.go`.
   - Covered by card 3 in full.
6. **`ExtraRoundOpen` reads `AtHardCap`.**
   - Set: the `AwaitsOperator: true` fixtures in `TestEscalationEligible`, `TestLoomArbiterSeam_AwaitsOperator`, `TestCirclingVerb_Records`, `TestCirclingVerb_Refusals`, `TestCall_SpawnPath` and `TestSeam_JudgeRulings`.
   - `TestDecideDrive` uses `driveFacts`, a different struct, so it needs no change.
   - Covered by card 3 in full.
7. **The `accept-held` cell at `full` moves to `orch`.**
   - Set (tests): `TestGoDriver_HandBackClassOfAStop`, `TestRoundHeld`, `TestModule_HoldsARoundTheTableHoldsAtFull`, and the circling tests `TestCirclingVerb_Refusals`, `TestCirclingVerb_AcceptsFinalizeFixReviewHalt` and `TestCirclingVerb_Records`.
   - Set (prose and docs): the Bouncer wording, the arbiter stencil, `sheddriver/doc.go:42-43`, and the file comment of `held_test.go:1`.
   - Card 8 covers the tests and the Bouncer and stencil wording.
   - Missed: `sheddriver/doc.go:42` (finding 3), and the `RoundHeld` reading in `held_test.go` (finding 2).
8. **`RenderActions` gets new columns and takes a reading.**
   - Set: `beamcli/autonomytable.go`, `autonomytable_test.go:46`, the block at `docs/overview.md:2520`, `stopclass/doc.go:30`, and `pattern/PATTERN-autonomy-table.md:22`.
   - Covered by cards 12 and 15 in full.
9. **Prose names rows instead of levels (D10).**
   - Set: the `contracts/orchrole/` files, `board-policy.md`, the two autonomy stencils, and the Autonomy section of `docs/overview.md` at lines 2452 and 2517.
   - Card 14 covers the role, policy and stencil files; card 15 covers parts of the overview.
   - Missed: `docs/overview.md:2452` and `:2517` (finding 1).
10. **`beam.autonomy_cells` key and the landing notice.**
    - Set: `configChangeNotice`, `BoardSettingKeys` and `touchesBoardSetting`, `autonomyTableKeys`.
    - Covered by cards 5, 12 and 13.

**Findings**

1. **MEDIUM, consistency.** Location: card 15 (`_lym/plan/15-glossary-docs-pattern.md`), `docs/overview.md`.
   - Card 15 rewrites only some paragraphs of the overview's Autonomy section. Two sentences there will still say the role names levels after card 14 changes the role to name rows.
   - `docs/overview.md:2452`: "A role rule that leaves a step to the operator names the levels it holds at, and at `full` gives way to the table."
   - `docs/overview.md:2517`: "and each of its rules that leaves a step to the operator names the levels it holds at."
   - Fix: card 15 names both sentences and rewords them to "names the row by id and points at `lym beam autonomy`".
2. **MEDIUM, consistency.** Location: card 8, `internal/autonomyengine_test#TestModule_HoldsARoundTheTableHoldsAtFull`.
   - Card 8 plans to keep this test's hold by faking `Deps.Level` with an `accept-held@full: held` override.
   - The hold does not depend on that fake. It comes from the test's own `HeldRound` closure, which calls `arbiterstop.RoundHeld(level, facts)` (`internal/autonomyengine/held_test.go:64-66`).
   - `holdsAt` asks the closed row `held-round-hold`, so the override in `Deps.Level` never reaches `RoundHeld`. After card 8 the closure's reading has no override, `RoundHeld` answers not held, and the test fails.
   - The file comment (`held_test.go:1`, "a run the settlement table holds at full") also becomes false.
   - Fix: card 8 also puts the override into the reading the `HeldRound` closure passes to `RoundHeld`, and rewords the file comment.
3. **LOW, consistency.** Location: cards 7 and 8, `internal/sheddriver/doc.go`.
   - `internal/sheddriver/doc.go:42` says the settlement table holds an accept "at full autonomy or a level that does not read". After card 8 that is true only under an override or an unread place.
   - Cards 4 and 7 list `sheddriver/doc.go` only under Uses, and no card edits it.
   - Fix: card 8 adds `internal/sheddriver/doc.go` to its Edit targets and rewords line 42 to name the `accept-held` override, an unread place or an unread level.

**Tool calls**
1. Searched for readers of `RenderActions` and the table header, test callers of `AutonomyWithRefusal`, test callers of `RoundHeld`, and tests asserting the old level prose. The pre-read had no test-side search for these.
2. Searched `docs/overview.md` for held-at-full and level-naming wording, and production readers of `AwaitsOperator`. The pre-read did not cover the docs.
3. Found the sections holding `docs/overview.md:2452` and `:2517`, to check whether card 15's paragraphs cover them.
4. Read docs on the hard cap and `lym beam autonomy`, and the paragraph above the table block.
5. Read the test functions in `autonomy_integration_test.go`, and the package docs in arbiterstop, shedadapters and sheddriver that describe the operator-alone mark.

No throwaway repositories were created.

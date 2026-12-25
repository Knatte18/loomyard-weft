```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points, and each goal point back to the diff (lens code-scope).

**Decisions** (decision record alone; it has no `Added after Discussion` entries)
- G1: `planCellFold` takes the stricter verdict whatever the name order.
- G2: `intakeStep` sets `Triage.LineOwed` whenever an intake was concluded, and still returns the level error.
- G3: `ValidateMachine` refuses a moved key as moved and names its new path, with a way forward that works for the machine layer.
- G4: the missing space in the `raddleFileEngine` case of `arbiterRecipeDescription`.
- G5: a case in an existing test for each of G1 to G3, and none for G4.

**Per change**
1. `autonomyfold.go`, the `default` case of `planCellFold` calls `stricterVerdict`: G1.
2. `autonomyfold.go`, `stricterVerdict` gains the empty-`b` guard and a new doc sentence on unknown verdicts: forced by change 1. The new call passes the file's raw values, which the old contract ("must be the operator, the orch, the module or empty") excluded.
3. `intake.go`, `intakeStep` control flow, the `errors` import and `errors.Join`: G2. The rewritten doc comment is forced, since the old one said "at a level that was read".
4. `layers.go`, the `MovedKeyIn` check in `ValidateMachine`: G3. Its new doc line is forced by it.
5. `layers.go`, new helper `machineMoveWayForward`: G3, the clause on a way forward that works for the machine layer.
6. `arbiterprompt.go`, the space before `arbiterRepairVerbs`: G4.
7. `autonomyfold_test.go`, one new row in `TestReinterpretAutonomyTwoLevels`: G5 for G1.
8. `intake_test.go`, a new block in the subtest `AnIntakeConclusionOwesALineOnlyWhileANoteIsFresh`, with the `errors` import: G5 for G2.
9. `layers_test.go`, the `machineMoved` spec and two rows in `TestValidateLocal`: G5 for G3. The two rows cover the two branches of change 5, so the second is not extra scope.

**Per decision**
- G1: changes 1 and 2.
- G2: change 3.
- G3: changes 4 and 5.
- G4: change 6.
- G5: changes 7, 8 and 9. No test was added for G4, as asked.

No change traces to none, and no decision is left unbuilt. No commit carries a `Pattern-Departure:` trailer, and no change needs one for scope.

**Findings:** none.

**Tool calls:** none. No throwaway repository was created.

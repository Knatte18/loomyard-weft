```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code and tests the fix changed (fix-code-correctness lens).

no findings

I traced these without running tests:
- **F1:** the new test fails with the old order, since the record is removed before the failing clear.
- **F2:** only `jacquard-recipe.yaml` declares `approve_seam: plan`, so the added `on_stuck` walk reaches no other recipe's rows. The Code ring rows fail without the fix.
- **F5:** with the old tapestry fallback, the bare `Finalize` dependency reads as planned, so the test fails. `countsAsPlanned` has one caller.
- **F6:** a nil parse error still marks its slug unapproved, and an empty map still goes to the check session.
- **F4:** the `SketchClearsIt` row is not masked, because `MakeSketch` assigns `sketchOf`'s result without normalizing it.
- **F8, F9:** both tests fail if the behaviour they pin is removed.
- **F3, F7, F11, F13:** nothing wrong found. F7 and F13 have no test of their own.

Tool calls:
- Grep of `normalizeTask` and `clearEndedRunFacts`: my context did not show whether anything else clears `ahead_of` on the Sketch path.
- Grep of the other recipes, plus `peerRecipe`: my context lacked their `approve_seam` rows and the old recipe fallback.
- Grep of `approve_seam: plan` and the `normalizeTask` call sites in `task.go`: the previous output left both unsettled.

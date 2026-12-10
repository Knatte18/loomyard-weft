verdict: fixed

## Parent changes

## Fixes

- 81c096746 — `envkit.FullEnv`'s model registry held only `opus`, so every recipe build over it failed once the Weave row built Weaver, whose shipped `weaver.ladder` opens on `sonnet`; the registry now carries `sonnet` too. This fixed `TestBuild_EveryRegisteredEngineBuilds/Implementer` and the loomrecipe tests that failed in `New()`.
- 33a03b517 — the loomrecipe fixtures faked only Webster's run, so runs through the Weave row hit Weaver's adapter with an empty outcome, and `TestNew_ShapeMatchesRecipe` still expected Webster's producer on the Weave row; the fixtures now fake Weaver's run with its `done` outcome and the shape table expects Weaver's producer. This fixed the remaining sequence, resume, escalation and plan-split tests.
- 98a586a84 — `TestCommand_MergeScenario/MergeInConflictIsStagedAndConcluded` seeded a Webster state with no begun batch, so merge-in fell back to the `arras.implementer` setting, now `weaver`, found no Weaver run and warned nothing; the seeded state now holds a begun batch, which makes Webster the active implementer whatever the setting names, and the test's assertion is unchanged.

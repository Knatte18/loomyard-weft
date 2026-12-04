# fabriccli and hubreconcile tests clone one shared hub

`clone-tests-shared-hub` · Task · enhancement, fabric, testkit · running · Code-Burler-Review

## Seen (2026-12-04, a whole tier2 run on Neve)

`internal/fabriccli` takes 92 s and `internal/hubreconcile` 41 s of a 364 s tier2 run.
Their git and clone scenarios take 30–47 s each, such as `TestCommand_CloneAndReconcileOverAClonedHub`, `HubMutationScenario` and the `TestEnsure_*` tests,
each building a hub from scratch.

## Idea

Give both packages a shared hub fixture built once per package and cloned per test, as `fabricengine` got,
so each test starts from a copy instead of building its hub.
Keep every assertion; measure each package before and after on the same machine and put both numbers in the change description.

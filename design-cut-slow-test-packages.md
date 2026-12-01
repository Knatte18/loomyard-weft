# Cut the Go test packages over one minute to broad tests

`cut-slow-test-packages` · Note · enhancement, testkit

Depends on: [`tests-broad-not-every-corner`](design-tests-broad-not-every-corner.md)

## Seen (2026-12-01)

Go test time in gate runs grew over the last two to three weeks.
An investigation of 2026-12-01 lists the slowest test packages from the gate's run records; its list goes into this note when it reports.

## Idea

Cut each package over one minute in deletion-only work: merge narrow tests into broad catch-most ones and drop tests that cover a single corner,
following the operator decision recorded in `tests-broad-not-every-corner`.
Bundle packages by module into tasks, so no two parallel tasks change one package.

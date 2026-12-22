# Cut the narrow tests and doubled code left in the landing, fabric and git layers

`landing-fabric-cut` · Task · enhancement, testkit, landing, fabric, git · draft

Depends on: [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md), [`tent-out-5-rest`](design-tent-out-5-rest.md), [`landing-fabric-gate-bench`](design-landing-fabric-gate-bench.md)

## Goal

Cut the code that `test-cut-landing-fabric` made removable: narrow tests first, then production code its restructuring left doubled.

Operator decision (2026-12-22): `test-cut-landing-fabric` restructured these packages so that cutting afterwards becomes easier, and a follow-up task does the cutting.

That run moved the rules of landing, fabric, teardown and git into pure functions with table rows, and gave each package one rig and a few broad flows.
It kept most narrow tests, since its record kept every test that asserts anything no row or flow holds, call order and log lines included.
`docs/benchmarks/test-cut-landing-fabric.md` lists each kept test with its reason and holds the figures after the run.

## Scope

- `internal/landingshed` and `internal/landingcore`
- `internal/pairteardown`
- `internal/fabriccli`
- `internal/gitrepo`
- `internal/fabriccore` and `internal/fabricengine`, for what the moved rules left doubled

This task only removes and folds: it moves no more rules, and adds no package, rig or flow.
Every verb keeps its inputs, outputs and refusals.

## Tests

Go through the kept tests in `docs/benchmarks/test-cut-landing-fabric.md`, package by package.

- Delete a narrow test when a table row holds its rule, even where the test also asserts wiring that no row or flow holds,
  such as call order, a log line, how an error is wrapped or the wording of a message.
- Keep a test whose failure would mean lost work, a landing of code that was not gated or reviewed, a wrong push or a removed pair that was still in use,
  when nothing else would catch it.
  Name each kept one in the change description with the failure it guards against.
- Where one assertion of a narrow test is worth keeping, add it to an existing row or flow step and delete the test.
- Delete the stand-ins, fixtures and helpers that nothing uses afterwards.
- Replace no test or module with recorded or imitated behaviour.
- Lower each package's builder cap to its count after the cut.

## Production code

`internal/landingcore` has one facts struct and one answer type for nearly every choice, while its callers still read the facts and act on the answers.

- Fold facts structs and answer types that serve one caller and carry the same fields as another.
- Where a caller only copies fields into a facts struct and the choice is a single condition, put the condition back at the caller and delete the function, its types and its rows.
- Delete branches in the callers that a core function now decides.
- Cut comments that restate a field's or a constant's name.

## Done when

- Test lines and production lines are both lower than before this task, in total over the packages above.
- The change description gives each package's test lines, production lines and tier1 git calls, on three points:
  before `test-cut-landing-fabric`, after it, and after this task.
- Every gate passes.

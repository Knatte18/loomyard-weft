# Replace landing, fabric and git layer narrow tests with broad flows

`test-cut-landing-fabric` · Task · enhancement, testkit

Depends on: [`fixture-pair-add-cheap`](design-fixture-pair-add-cheap.md), [`dobby-pass-pause-followup-ed4690`](design-dobby-pass-pause-followup-ed4690.md)

## Goal

Replace the narrow tests of the packages this task touches with a few broad flow tests, as the fabric engine's tests were cut.
The operator asked on 2026-12-19 for a large cut of the test code, which has outgrown the production code.
No percentage is set: cut what the method below allows.

## Take the fabric engine's cut as the model

Read these commits before Discussion and follow their method:

- `836cd4121`: the decisions (rules) the engine made inside git-driven code moved into `internal/fabriccore` as pure functions over what was read, each with a table-driven test; the engine keeps the reads and side effects and asks the core for each decision.
- `762fdbfba`: one shared test rig per package and the first broad flows.
- `42172d7c2`: the narrow engine tests replaced by broad flow tests, once every rule had a table row.
- `1031baff2` and `de651725f`: scenario tests collapsed and duplicates across layers cut.
- `pattern/PATTERN-test-speed.md` holds the rules the gates check.

## Method

- Map each package's rules: decisions a test now proves through a real hub or git.
- Move each such rule into a pure function, in the package or a core package beside it, with a table test.
- Build one shared rig per package and a few broad flows that prove the reads, decisions and actions wire together.
- Delete the narrow tests the table rows and flows cover, tests that re-check a rule a lower package tests, and tests that pin wording or one past finding.
- Delete helpers and fixtures nothing uses after the cut.
- Discussion may conclude that a package needs no rule move and only a fold; plan it lightly then.

## Done when

- No rule is left untested: each sits in a table row or a kept flow.
- The change description gives each package's test lines and tier1 git calls before and after.
- Every gate passes.

## How to run it

The change is wide: hand each package to its own subagent in the plan's batches.
## Deleting tests

The plan gives the deletion of narrow tests one card per package, working from the list that `go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package>` prints, never one card per test; cards are written only for the new broad flows and core rows (operator, 2026-12-19).

Run the report as `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package> -out .scratch/test-redundancy-<task slug>.md`, adding tier2 when a package holds tier2 tests; the file is not committed, so concurrent runs do not collide on `docs/benchmarks/test-redundancy.md`.

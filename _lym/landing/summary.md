# Move fabricengine rules into fabriccore and cut their engine tests

The engine tests that remained in `internal/fabricengine` asserted rules that had no `internal/fabriccore` row.
Deleting them would have lost coverage, so the earlier collapse removed only 29 of 499 top-level engine tests,
those whose rule a core row already decided.
This change moves those rules into `internal/fabriccore` as pure functions with table-driven tests,
then removes or slims the engine scenario tests the new rows cover.
Top-level test functions go from 473 to 466 in `internal/fabricengine` and from 83 to 130 in `internal/fabriccore`;
the engine files lose 1703 lines and gain 533.
The engine keeps the reads and the side effects, and calls the core for each decision.

## What moves into `fabriccore`

Each rule is a pure function over what fabric has read, with its own test table:

- a beam line's rules (`beamline.go`);
- the rewrite classification (`rewrite.go`);
- a committed tree's anchor rule (`treeanchor.go`);
- the code tip reading and the detach restore rules (`codetipread.go`, `detachrestore.go`);
- push owing, reconcile fast-forward (`pushowed.go`, `reconcileff.go`);
- the remote reset and local drop decisions (`resetremote.go`, `droplocal.go`);
- the worktree list rules (`worktreelist.go`);
- the commit merge guard, the board write paths and the clean reason (`commitguard.go`, `boltstage.go`, `cleanreason.go`);
- a pair's health verdict (`health.go`);
- the warp binding rules and a clone's own checks (`warpbinding.go`, `clonechecks.go`);
- the landing read rules (`landingreads.go`).

`internal/fabriccore/doc.go` documents each moved group.

## What changes in `fabricengine`

- `bolt.go`, `clone.go`, `codebinding.go`, `destroy.go`, `drift.go`, `reflog.go`, `remove.go` and the other callers of a moved rule
  now call the `fabriccore` function directly, with no engine delegate in between.
  For example, the warp name is derived by `fabriccore.DeriveWarpName`.
- The integration and unit tests that asserted a moved rule are deleted or cut to what the core rows do not decide.
  `matchparent_test.go` is removed, and `warpbinding_test.go`, `healthreason_integration_test.go`
  and `cleanreason_integration_test.go` shrink the most.
  Tests of behaviour no core row decides stay in the engine.
- `builderCallCap` in `internal/fabricengine/builderbudget_test.go` drops from 2035 to 2001,
  so a new engine test of a rule fails the cap and the rule goes in a core row instead.

No behaviour change is intended: each moved rule keeps its previous inputs and answers.

## Design decisions

- A rule moves only when it can be a function of a snapshot; reads and git calls stay in the engine.
- An engine test is deleted only when a core row asserts the same rule.
  A test that exercises the wiring, or a rule no row decides, stays.

## To check by hand

- The change does not yet reach one real-repository engine test per action kind and one per flow shape.
  Some rules remain in `internal/fabricengine` rather than in `fabriccore`, and their engine tests remain with them.
  A reviewer should confirm that what remains is wiring or a rule that cannot be a pure function.
- An engine test cut here may lack a core row that decides the same rule.
  Check the largest cuts first: `matchparent_test.go` (deleted), `warpbinding_test.go`,
  `healthreason_integration_test.go` and `cleanreason_integration_test.go`,
  against `warpbinding_test.go`, `health_test.go` and `cleanreason_test.go` in `internal/fabriccore`.
- No regression check ran for this change, so run the `internal/fabriccore` and `internal/fabricengine` tests before merging.

## Merge danger

**Door:** two-way
**Blast radius:** fabric

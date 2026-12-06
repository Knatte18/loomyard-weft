# Inline boardengine.planHoldWrite into WriteHold

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` failed on
`internal/boardengine/ownerplan.go:261:6: internal/boardengine.planHoldWrite is reached by no main package of the module`.

`planHoldWrite` held the store-level decision of `WriteHold`, and `WriteHold` was its only production caller.
No main reaches `WriteHold`, which is already allowlisted as test-only code:
it writes the hold record that only `boardengine` writes, for other packages' tests.
The guard flags the callee of an allowlisted function on its own, so `planHoldWrite` failed it.

This change moves the body of `planHoldWrite` into the closure `WriteHold` runs under the board write, and deletes the function.
The behaviour is unchanged:
a hold of another machine stands and is returned in `HoldWrite.Standing`,
a hold of the same machine with the same kind and subjects is a repeat and writes nothing,
and any other hold is appended and saved.
Machines are still compared through the store's registry, so a hold under a former name reads as the same machine.

## Design decisions

- `WriteHold` stays.
  Deleting it would leave the tests of several packages with no way to plant a hold
  short of writing the hold record directly, which only `boardengine` may do.
- `planHoldWrite` is inlined rather than allowlisted.
  Its only purpose was a git-free table test, and the hold-flow integration test now covers most of the same decision.
- The table test of `planHoldWrite` in `ownerplan_test.go` is removed with it.
  `TestHoldSetterPlans` keeps its fix-hold and clear cases.
- Of the branches the table covered that the flow test lacked, only a hold of another machine standing is pinned, in `TestHoldWrites`.
  It writes over a hold of `osl46` and asserts that nothing is written, that `Standing` names `osl46`, and that the origin head stays put.

## To check by hand

- The table test also covered a hold under a former machine name reading as a repeat and a hold of another kind being appended beside the first.
  The flow test pins neither case, and no other test in `internal/boardengine` names `sameMachine`.
  Check that this loss of direct coverage is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** boardengine

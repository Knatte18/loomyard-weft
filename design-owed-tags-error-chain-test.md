# No test pins that pushOwedTagsByRule keeps the transport error chain of a failed origin read

`owed-tags-error-chain-test` · Note · enhancement, fabric, testkit

Depends on: [`fabric-core-records-guards`](design-fabric-core-records-guards.md)

## Seen

The change description of `fabric-core-teardown` (2f6e79a6b) says no test asserts that the error `pushOwedTagsByRule`
(`internal/fabricengine/remoteteardown.go`) returns for a failed origin read keeps its transport error chain.

## Idea

Add a test row whose origin read fails with a transport error and assert with `errors.Is` that the returned error still wraps it.

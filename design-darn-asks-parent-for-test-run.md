# darn writer asks its parent to run a reported failure test, which the orch never does

`darn-asks-parent-for-test-run` · Task · bug, darn, stencil · draft

Depends on: [`writer-timeout-notice`](design-writer-timeout-notice.md)

## Seen (2026-11-29, Neve)

Two darn writers in one hour, `webster-test-fixes` and `readopt-test-needs-replayer`, asked the orch by creel to run the one test their task's reported failure names.
`internal/darnengine/spec.go` says so by design: with `GateFixed`, "the writer asks its parent for the single run of the test a task's reported failure names".
The orch role forbids the orch any test run (`lym gate test` included), so each ask costs a round trip, and the writer then runs the call itself.

## Idea

Let the writer run that single reported-failure run itself, as it runs its single measuring run, and drop the ask to the parent from the darn stencil and `DarnTable`.

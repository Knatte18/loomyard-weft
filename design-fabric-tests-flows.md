# Engine broad tests, part 2: the remaining flows, the destruction gate table, per-call trace2 directories and the cut to 60 tests

`fabric-tests-flows` · Task · enhancement, fabric · draft

Decision record: [Sketch](decision-fabric-tests-flows.md)

Depends on: [`fabric-tests-locks`](design-fabric-tests-locks.md)

Filed from the Sketch `fabric-engine-redesign`.

Takes: fabric-tests-locks' rig and assertion helpers; D1's table rows for the test count, the builder calls and the per-call trace2 counting run
Delivers: D7's remaining flow tests: reconcile local and against origin, clone fresh and adopting, pull fast-forward and rewrite, push success and the rejection classes, commit of records scoped, merge landing and handover, takeover; the destruction gate's four checks as one table-driven test through the exported verbs that destroy; D1's per-verb-call `GIT_TRACE2_EVENT` directory, set for that call alone when a counting run asks for it and off otherwise; the deletion of every other engine test but `TestEngineTests_StayWithinTheBuilderCallCap` and `TestBuilderCalls`, with `builderCallCap` set to the measured total. This part's landing commit is D1's before side
Exports: the counting-run switch the broad tests read, documented in the rig, which fabric-redesign-measure runs on both sides

The part changes these packages:

- internal/fabricengine (about 1500 changed lines)

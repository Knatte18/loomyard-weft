# The engine's remaining rules move into fabriccore as table rows over read facts

`fabric-core-last-rules` · Task · enhancement, fabric

Decision record: [Sketch](decision-fabric-core-last-rules.md)

Depends on: [`fabric-git-reads-typed`](design-fabric-git-reads-typed.md), [`pr-review-pair-verb`](design-pr-review-pair-verb.md)

Filed from the Sketch `fabric-engine-redesign`.

Takes: fabric-git-reads-typed's typed reads, among them the `ls-remote` listing the seed-push outcome takes as its listed tip; the rule sites `originTargets` (originreconcile.go), `weftPathspecFilter`'s keep-or-drop choice (recordsgit.go), `namesWiredInSiblingWorktrees` (junction.go) and `scratchLinkedInSibling` (scratchlink.go), `seedPushOutcomeUnknown` and `withdrawUnansweredSeedPush` (destroy.go), `settleWeftMarker`, `reconcileWarpBinding` and `checkJunctionHealth` (reconcile.go), `siblingDirtOutsideRecords` (remove.go) and `branchStopWayForward` (originreconcile.go)
Delivers: every D5 rule as fabriccore table rows over snapshot fields, each refusal's wording and way forward as core data on the refusal, and the engine left reading the facts and running the actions; D8 and D9 bound the change
Exports: the new snapshot fields and rule functions in internal/fabriccore that fabric-reader-first and fabric-reader-rest read the facts for

The part changes these packages:

- internal/fabriccore (about 700 changed lines)
- internal/fabricengine (about 250 changed lines)

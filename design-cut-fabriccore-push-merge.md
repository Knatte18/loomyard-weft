# fabriccore: trim the push, pull, Bolt, merge, removal, teardown and takeover tables

`cut-fabriccore-push-merge` · Task · enhancement, fabric

Decision record: [Sketch](decision-cut-fabriccore-push-merge.md)

Depends on: [`cut-fabriccore-small-tables`](design-cut-fabriccore-small-tables.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Parts C2 and C3 of D11, one part by the operator's decision of ten parts, over the helper file of cut-fabriccore-small-tables. Of D7 it builds the push, pull, replay, Bolt, failed-push record, origin judge and targets, ended runs and records reads, and the merge, landing, removal, teardown, takeover and anchor tables. TestPlanBoltSquash, TestCheckSquashedChain, TestBoltSquashRule and TestRealignVerdict keep their names.
Delivers: These tables hold a row per outcome that guards a risk, and the package's cut is whole.
Exports: No production symbol is added.

The part changes these packages:

- internal/fabriccore (about 650 changed lines)

# Card 6: replay classification

The card said `seedsignature_test.go` held only the `TestSeedCommitSignature` rows that move to the core,
but it also pinned the unexported `binaryLabel` rendering, which the core cannot reach.
Those rows were dropped with the file, so the label format now has no direct test.

The card's moved rows drive the replay through the public `(*Bolt).Pull`, which reads the run ledger at the local head.
The original mistyped-title fixture for a failed by-entry apply therefore failed at that read,
and the fixture had to mistype the merge base alone.

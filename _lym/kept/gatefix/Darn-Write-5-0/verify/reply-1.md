Fixed: `TestTearDownLeftovers_RemovesALandedACancelledAndAHaltedReviewPairAndTheirWorkspaceFolders` seeded the halted review's board entry with `origin_branch` and no recipe, which board validation rejects.
The seed in `internal/beamcli/dobbyleftover_integration_test.go` now sets `"recipe": "sampler"`. Every assertion is unchanged. Committed as `fix: seed the halted review's board entry with the sampler recipe`.

Left: nothing.
`lym gate test --gate darn-write` passes in tier1, the vet tier and the guard tier, with no other failures.

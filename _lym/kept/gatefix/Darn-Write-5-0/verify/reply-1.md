Both listed failures are fixed and committed.

- `TestHubLandDeps_Flow/ReadyReads`: the squash-merge step before it reset the beam but left the squash commit on the origin's parent, so the parent did hold work the beam lacked. The step now resets the origin's parent too. No assertion changed.
- `TestCLIForm_EveryCommand`: shortened the `lym beam ready` long help to fit the 2000-byte cap. The cut details already stand in the `beamcli` package doc.

`lym gate test --tier tier1 ./internal/beamcli`, `lym gate test --gate darn-write`, the tier0 file-length test the gate named and `lym loom lint-comments` passed.

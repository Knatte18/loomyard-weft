# Count an extensionless card target for its parent directory

`planparser-extensionless-targets` · Task · bug, loom · draft

Depends on: [`run-machinery-core`](design-run-machinery-core.md), [`autonomy-two-levels`](design-autonomy-two-levels.md), [`raddle-filed-line-false-park`](design-raddle-filed-line-false-park.md), [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md), [`loomcli-test-restructure`](design-loomcli-test-restructure.md)

## Seen

In run lymnet-farm-layer, card 16 renamed extensionless data files such as `lymnet/farmserve/testdata/dpkg/neve-status`
and the probes under `lymnet/testkit/farmkit/probes/`.
The card verify gate listed each of them as a Go package and failed.

## Idea

`internal/planparser` counts a card target that is an extensionless file for its parent directory, as it does for a file with an extension.
The run's commit 2c34bc1ec held such a fix in `internal/planparser/targetdirs.go` with a test in `cardpackages_test.go`;
it was reverted there as out of scope and can serve as the starting point.

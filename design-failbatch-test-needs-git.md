# TestFailBatch fails outside a git checkout

`failbatch-test-needs-git` · Note · bug, webster, gate

## Seen

In the Septim bench (2026-11-29) the tree was sent by `git archive` with no `.git`, and `TestFailBatch` in `internal/websterengine`, a tier0 test, failed there.
The farm design in `remote-gate-farm` sends trees with no git checkout, so every tier would fail this test there.

## Idea

Make the test build the git repository it needs in its own temp directory, instead of reading the checkout it runs in.

# driftcli integration tests repeat the engine capture and compare cases

`driftcli-repeats-engine-cases` · Task · enhancement, drift · draft

Depends on: [`test-cut-cli-misc`](design-test-cut-cli-misc.md)

## Goal

The integration tests of `internal/driftcli` repeat the capture and compare cases of the engine.
`TestRunCapture` and `TestRunCompare` in `internal/driftengine` now hold those cases,
so cut the `driftcli` tests down to their wiring.

## Method

- Delete a `driftcli` case only when a `driftengine` test on the main branch proves the same rule.
- Keep what only the built verbs show, such as a detached capture outliving its caller
  and the end of a capture by a teardown.
- Delete helpers nothing uses after the cut.

## Done when

- No rule is left untested.
- The change description gives the package's test lines before and after.
- Every gate passes.

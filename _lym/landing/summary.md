# Keep the gated fragment's no-gate match in the darn prompt tests

This change makes no code edit.
It records a ruling on a concern left open by `41c7557e0` ("darn writer runs its own reported-failure test"):
no bug is fixed, because the remaining `gatedNoGateStep` match is allowed.

While that change was being made, the constants `gatedReportedFailureRun` and `gatedReportedFailureAsk` were added,
pinning static prose in the gated Step 4 fragment.
They and their assertions were removed before the change landed, so that commit carries neither.
The commit shortened the `gatedNoGateStep` match to ``3. Run no `lym gate test` yourself``,
and it asked a reviewer to check whether that remaining match is acceptable.
The match is in `internal/darnengine/spec_test.go` (`TestDarnSpec`)
and `internal/loomcli/wiring_darn_test.go` (`TestWire_DarnRecipe`).

## Design decisions

- The match stays.
  `PATTERN-test-speed` forbids a test that pins a stencil's static prose,
  but it lets a stencil test pin a fragment that Go chooses.
  Go renders either the gated or the ungated Step 4 fragment, and `DarnInputs.GateFixed` records which.
  Each test checks that the chosen fragment's line is in the prompt and the other fragment's line is not.
  `gatedNoGateStep` marks the gated fragment, and `ungatedTestStep` marks the ungated one.
- The match is the opening words of the no-gate item, which only the gated fragment carries.
  It stops before the words that name item 1's run, so a change to those words leaves the match intact.
- No test covers the reported-failure wording, as `41c7557e0` states.

## To check by hand

- The length of the `gatedNoGateStep` match, in `internal/darnengine/spec_test.go`
  and `internal/loomcli/wiring_darn_test.go`.
  It is not the shortest prefix that tells the fragments apart:
  ``3. Run no `lym gate test` `` would also do so against `contracts/stencils/darn/darn-fragment-make-change.md`.
  Check that keeping the word "yourself" in the match is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** none

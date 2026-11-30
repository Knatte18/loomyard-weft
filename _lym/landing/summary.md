# Keep the gated fragment's no-gate match in the darn prompt tests

This change makes no code edit.
It records a ruling on a concern left open by `41c7557e0` ("darn writer runs its own reported-failure test").

That commit deleted `gatedReportedFailureRun`, `gatedReportedFailureAsk` and their assertions, which pinned static prose in the gated Step 4 fragment.
It also shortened the `gatedNoGateStep` match to ``3. Run no `lym gate test` yourself``,
and it asked a reviewer to check whether that remaining match is acceptable.
The match is in `internal/darnengine/spec_test.go` (`TestDarnSpec`) and `internal/loomcli/wiring_darn_test.go` (`TestWire_DarnRecipe`).

## Design decisions

- The match stays.
  `PATTERN-test-speed` forbids a test that pins a stencil's static prose,
  but it lets a stencil test pin a fragment that Go chooses.
  Go renders either the gated or the ungated Step 4 fragment, depending on `DarnInputs.GateFixed`.
  Each test checks that the chosen fragment's line is in the prompt and the other fragment's line is not.
  `gatedNoGateStep` marks the gated fragment, and `ungatedTestStep` marks the ungated one.
  Without these markers, neither test would show which fragment Go chose.
- The match is already the shortest prefix that only the gated fragment's no-gate item has,
  so a shorter match would no longer tell the two fragments apart.
- Nothing remains of the deleted assertions, and no test covers the reported-failure wording, as `41c7557e0` states.

## Merge danger

**Door:** two-way
**Blast radius:** none

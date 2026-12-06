Findings:

LOW: `TestGoDriverDeps_CarryTheConfiguredNetworkWait` in `internal/loomcli/notifystamp_integration_test.go` has a doc comment that omits the new assertion that wire carries the gate.yaml scoper into `Env.HubLanguage`. Suggested: add a line to the comment.

LOW (cosmetic): the `""` row in `entries_gate_test.go` produces the subtest name `parts_under_hub_language_`.

No twin was missed: wire, entries_gate.go and NewPartsGate each have a test, and validate.go keeps its round-1 rows.

Tool calls: 1. `grep -rn "NewPartsGate(\|partsparser.Validate("` over non-test Go files, for the list of callers.
No throwaway repositories.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/project-goal-and-budget/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/boardcli.TestPayloadUse_MatchesDeclaredKeys/every_payload_command_has_a_row:
internal/boardcli/payload_test.go:79: board accept-check spells a payload in Use "accept-check {slug|id|handle, check, reason, agreed_by, why?}" but has no row in this test
internal/boardcli/payload_test.go:79: board approve-goal spells a payload in Use "approve-goal {slug|id|handle, why?}" but has no row in this test
internal/boardcli/payload_test.go:79: board goal spells a payload in Use "goal {slug|id|handle}" but has no row in this test

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/peer-approve-hubs-slots/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/peercli.TestPeerVerbs/an_approval_from_a_pending_offer_that_is_not_answered_yes,_has_no_terminal,_finds_two_offers_or_admits_no_hub_changes_nothing/NoTerminalAndNoHubsOrSlots:
internal/peercli/cli_test.go:520: approve exit = 1, output "{\"error\":\"lym peer approve: the approval shows the pairing code and asks for the operator's yes at a terminal, and this process has none; way forward: run the verb in a terminal, naming --hubs \\u003corigin\\u003e[,\\u003corigin\\u00...

github.com/Knatte18/loomyard/internal/peercli.TestPeerVerbs/an_approval_from_a_pending_offer_that_is_not_answered_yes,_has_no_terminal,_finds_two_offers_or_admits_no_hub_changes_nothing/NoTerminalAndNoSlots:
internal/peercli/cli_test.go:520: approve exit = 1, output "{\"error\":\"lym peer approve: the approval shows the pairing code and asks for the operator's yes at a terminal, and this process has none; way forward: run the verb in a terminal, naming --slots \\u003ccount\\u003e or answering its qu...

github.com/Knatte18/loomyard/cmd/lym.TestCLITree_EveryCommand/root.Long_names_every_mounted_module:
cmd/lym/clitree_test.go:152: root.Long does not name mounted module "version"; add it to the Available modules list in newRoot()

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tent-mail-to-own-orch/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/creelengine.TestStore_TentedSenderMail/ATentedStrandsForwardToItsHubsUntentedOrchIsDelivered:
internal/creelengine/tenting_test.go:195: mail from ly:alpha:driver to ly:orch-2 error = creel: ly:alpha:driver runs inside a tent and ly:orch-2 does not, and creel carries no mail from a tented sender to an untented strand; nothing was posted; way forward: relaunch ly:orch-2 under tenter; want ...
internal/creelengine/tenting_test.go:204: mail journaled to ly:orch-2 = 0; want 1

github.com/Knatte18/loomyard/internal/creelengine.TestStore_TentedSenderMail/GuardsTheGoal_ATentedStrandsInjectIntoItsHubsUntentedOrchIsRefused:
internal/creelengine/tenting_test.go:192: mail from ly:alpha:driver to ly:orch error = creel: ly:alpha:driver may not inject into another strand's pane; send it mail with `lym creel post`; want a refusal naming the relaunch

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

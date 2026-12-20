---
round: 2
focus:
  - "In internal/tendercli/cli_test.go, TestInstallNetworkGate_TellsThePairsSlugAndInstallsNothingOutsideAHub runs its childTests rows on one shared hub, and InstallNetworkGate (internal/tendercli/gate.go) returns without installing when it cannot resolve the cwd or the board's lym is missing, leaving the process-wide gate in place. For each row, including HubScopeIgnoresTaskSlugEntry and HubScopeHeldByHubEntry, settle whether the row fails when its own install fails silently, and whether any state set to ensure that is itself removed or restored for later rows and tests."
  - "In the header comment of internal/tendercli/cli_test.go, settle whether its statement about which steps reset the pause record state matches the steps of the pause, repeat-pause, status, --status refusal and resume flow and the steps that call setLiveEntries."
---

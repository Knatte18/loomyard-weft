---
round: 1
focus:
  - "Where code and hub facts can now go, with the peer list gone. Follow `ownOffer` (lymnet/peerservice/exchange.go), `hubFactsReader.Hubs` (cmd/lym/hubfacts.go), the farm listener and farmserve admission, and farmcore.ChoosePeer. Settle whether what each names, serves or accepts matches D12's 'every farm that takes this machine's runs' and its bound on a machine that did not join with `--send`, including for a linked peer that does not farm for this machine, blocks it or is blocked, and whether comments and `unnamedHubWayForward` describe that behaviour."
  - "The move of per-farm-machine directories from SSH host and port to machine name (`adoptFarmMachineDir`, `recordFarmMachines`, `reachedAt` in internal/gatecli). Trace a throttle in force and the paired hubs through: a first gate call, an existing target directory, more than one old directory matching one destination, a shared or changed destination, a renamed machine, and the throttle verb or hub view running before any gate call."
  - "The four retired keys kept in files (`KeptRetiredKeys`, `warnKeptRetiredKeys`). Check every layer that can hold one, local and standalone included: does the load accept it, warn once, and name an unset command that runs and removes it from that layer; and does any reconcile or config write path drop or refuse it."
  - "The reinterpretation `FlagFarmEnabledEveryFarm` and its registration: is each hub with the farm on mailed exactly once, a hub with it off or no gate.yaml not at all, and do the flagged text and its `set` command say what D12 asks."
  - "Scope and leftovers against the record: docs/gate-farm.md as one guide for a tailnet machine, an SSH machine and a WSL farm, checked against the code's behaviour; docs/overview.md, the language guides, help texts and comments for removed keys, removed verbs, 'listed' peers or the operator's own machine names; and whether ordering and tie-break by machine name hold at every placement site."
  - "The rows the Loosened-Check trailers remove (TestLoadConfig, TestFarmBar, TestChoosePeerFarm, TestPeerVerbs, TestPickFarmMachine, TestChoosePeer): do the remaining tests still cover what their names and comments claim, and do they cover the D12 acceptance line."
---

Seed pass: no round has been judged yet.
The entries follow the decision record's D12 and the areas of the diff where removing the peer list changes behaviour.

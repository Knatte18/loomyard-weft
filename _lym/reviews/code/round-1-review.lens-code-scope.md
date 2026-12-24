```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing every change in the diff to a goal point and every goal point to its changes.

**Goal points and what builds them** (the record has no `Added after Discussion` entry)

| Goal point | Built by |
|---|---|
| G1: four keys leave the template, each with a load warning, none read | `internal/gateslot` config, keynames, template and doc; `KeptRetiredKeys` and `warnKeptRetiredKeys` in `internal/configengine`; `TestLoadConfig*`; `configreg_test.go` machine keys |
| G2: placement weighs every farm that takes this machine's runs | `farmcore.ChoosePeer`; `choosePeerFarm` and `resolvePeer`; `ownOffer`, `sendsTo`; `cmd/lym/hubfacts.go`; the listener |
| G3: equal candidates go by machine name | the sort in `ChoosePeer`; comments in `route.go`, `chooser.go` and docs |
| G4: throttle names a farm by its machine name | `farmMachineDir`, `adoptFarmMachineDir`, `pickFarmMachine`, `FarmMachines`; hubview, viewcli, lymdirs comment, `docs/hub-view.md` |
| G5: one mail per hub with the farm on | `FlagFarmEnabledEveryFarm`, `TestFlagFarmKeys` |
| G6: `docs/gate-farm.md` as one guide for tailnet, SSH and WSL | its restructured setup, the "A WSL farm" section, the own-user section |
| G7: overview and language guides name no removed verb or key | `docs/overview.md`; the language guides needed no edit, since my search finds no removed key there |
| G8: the reinterpretation exported and registered | the `internal/configreg/configreg.go` entry and its ID test |

**Changes and their trace**

| Change | Traces to |
|---|---|
| Retired keys kept and warned of | G1 |
| New `KeptRetiredKeys` spec field, configengine docs, `PATTERN-config-layers` text | forced by G1 |
| Peer list removed from choice, offer, farm connection and hub facts | G2 |
| `unnamedHubWayForward`, `peerCause`, `noFarmCause` texts | forced by G2 |
| `lym peer list` drops the hub's unlinked peers; `hubFarm` seam removed | forced by G1 and G2 |
| `PATTERN-gate-farm`, `peerengine` comments, netkit and peerservice tests | forced by G2 |
| Name order in choice and comments | G3 |
| Directory rename and adoption, throttle verb, hub view | G4; the adoption is forced by the rename |
| Reinterpretation and registration | G5, G8 |
| Guide and overview edits on farm keys | G6, G7 |
| Neutral machine names in help, comments, the orch template and the overview's Slack example (commit `4dd7c5d1e`, plus the `docs/overview.md` hunk) | no goal point; only the record's acceptance criterion "D2 no code, message or default names one of the operator's own machines" |

`internal/hubgeom` is in the entry's package list and has no change. The list is an estimate and no goal point needs a change there, so this is no finding.

**Findings**

1. **LOW, scope**, `internal/creelcli/cli.go:371`: the machine-name cleanup is incomplete.
   - The help of `lym creel post` still reads "A receiver may be an orch of another machine, as osl-1046::ly:orch".
   - The diff replaces the same kind of example in `internal/slackcli/cli.go`, `internal/machinecli/cli.go`, `internal/peercli/cli.go` and `internal/orchengine/template.yaml`. The D2 criterion covers messages.
   - Fix: use a neutral name, such as `laptop::ly:orch`.
   - Evidence: `internal/creelcli/cli.go:371`; `_lym/discussion/decision-record.md:81`.

2. **LOW, scope**, `internal/slackcli/cli.go:138` (also `internal/machinecli/cli.go:347`, `internal/machinename/machinename.go:145`, `internal/orchengine/template.yaml:12`, and the Slack example in `docs/overview.md`): the neutral-name edits trace to no goal point.
   - These files are outside the entry's package list, apart from docs, and no goal change forces the edits.
   - The record's D2 acceptance criterion does ask for them. If the handler counts that criterion as scope, reject this finding and keep finding 1. The edits are harmless, so I do not recommend a revert.
   - Evidence: `_lym/discussion/decision-record.md:3-23` and `:81`.

No goal point is left without a change.

**Tool calls**
- One search over docs and code for removed farm verbs and `gate.farm.slots`, with the lines around `internal/creelcli/cli.go:371`. My context had only the removed-key search and one truncated line of that help text.

I created no throwaway repository.

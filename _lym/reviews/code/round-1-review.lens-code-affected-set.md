```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning what the diff's changes force outside the lines it touches.

**Affected sets**

| Change | Set found | Covered? |
|---|---|---|
| Four keys removed from `FarmConfig`, constants, `FarmPeersKeyName` | `gateslot`, `gatecli`, `peercli`, `cmd/lym/hubfacts.go`, tests, `configreg` machine-key test, `docs/overview.md`, `docs/gate-farm.md`, language guides | Yes. The only names left are the retired constants, their docs and the notice text. |
| Hub peer list gone: every live peer is a candidate | `farmcore`, `gateslot/chooser.go`, `gatecli` docs and messages | Yes |
| Same, wording outside those packages | `internal/beamsetting/beamsetting.go`, `internal/dobbyengine/template.yaml`, `internal/peercli/doc.go` | **No**, finding 1 |
| `peerservice.Hub.Peers` removed | `ownOffer`, `sendsTo`, `cmd/lym/hubfacts.go`, `netkit/hubfacts.go`, `peerservice` and `cmd/lym` tests, `peerengine` docs, `unnamedHubWayForward`, `PATTERN-gate-farm` | Yes in code. **Test assertion dropped with no trailer**, finding 2. |
| `ChoosePeer` bars `PeerUnnamed` and `PeerUnlisted` removed | `peerCause`, `noFarmCause`, their tests, `placement_test.go` | Yes |
| `lym peer list` drops `unlinked` and `hub_config_error` | `peercli/doc.go`, help text, tests, `docs/gate-farm.md` | Yes, no reader of either key remains |
| Farm machine directory and `FarmMachine.Name` are the machine name | throttle verbs, `hubview/actions.go` `checkMachine`, `viewcli/farm.go`, `farm.html`, `lymdirs`, guide, hub-view doc | Yes |
| Same, matching the connected farm | `hubview/farm.go` `connectedRow` | **No**, finding 3 |
| `KeptRetiredKeys` | `configengine` load, `ValidateMachine`, `ValidateLocal`, `Unset`, `PATTERN-config-layers`, `configengine/doc.go` | Yes for load and unset |
| Same, the operator's reconcile | `configcli/reconcile.go`, `configcli/hubwide.go`, the generic unknown-key warning | **No**, finding 4 |
| New reinterpretation | `configreg` registration and ID-order test, `hubreconcile` runner | Yes |
| Neutral machine names in help and templates | `machinecli`, `slackcli`, `peercli`, `orchengine`, `machinename`, overview | **`creelcli` missed**, finding 5 |

No stencil in the set names a removed key, and my directive declares no PATTERN changes.

**Findings**

1. **MEDIUM, consistency.** `internal/dobbyengine/template.yaml:15` (`gate_host`)
   - Summary: the shipped config template still says `farm` takes "the slots of a connected listed peer alone" and "while every listed peer lacks only the release". No list exists any more. The diff changed the same wording to "live" or "linked" in `farmcore`, `gatecli` and the guide.
   - Same stale wording at `internal/beamsetting/beamsetting.go:138` and `:142`, and at `internal/peercli/doc.go:80` ("no linked, live peer is listed for it").
   - Evidence: those lines.

2. **MEDIUM, decision.** `lymnet/peerservice/meeting_integration_test.go:952-957`
   - Summary: `TestJoinedMachinesLinkAndNoOtherDoes` no longer asserts that a hub not naming the peer gets no farm connection. It now checks a hub with no token. No `Loosened-Check:` trailer in the range names this test.
   - D12 asks for the removal, so the fixer should leave it in place and defer to the parent.
   - Evidence: the diff of that file (`unnamed` became `tokenless`); a search of the range's commit bodies for the test name found nothing.

3. **LOW, design.** `internal/hubview/farm.go:272-274` (`connectedRow`)
   - Summary: a hub with one paired machine attributes any connected farm to that machine, whatever its name.
     - Every linked farm is now live, and own-user peers have no farm machine record. A hub with one farm-user peer and one own-user peer can therefore show the own-user farm's slots and holders under the other machine.
     - The shortcut could already misattribute with a mixed peer list. Names are now machine names, so an exact match is possible.
   - Evidence: `internal/hubview/farm.go:262-278`; `recordFarmMachines` skips peers with no destination, `internal/gatecli/farmmachine.go:93-96`.

4. **LOW, consistency.** `internal/configengine/config.go:342-346`, with the claim at `internal/configengine/layers.go:103-104`
   - Summary: when a file holds a kept key and another unknown key, the generic warning still tells the operator to run `lym config reconcile --apply`. That command sets `PruneUnknown`, so it should also remove the four keys the module means to keep for older builds, and nothing says so. I did not run it or trace `pruneSparse` itself.
   - Evidence: `internal/configcli/hubwide.go:324`, `internal/configcli/reconcile.go:58`; `KeptRetired` has no use in `configsync`, `configcli` or `hubreconcile`.

5. **LOW, scope.** `internal/creelcli/cli.go:371`
   - Summary: the help text still uses `osl-1046::ly:orch` as its example, one of the operator's own machines. The criterion "Review: D2 no code, message or default names one of the operator's own machines" covers it, and the diff neutralised the same kind of example elsewhere.
   - Evidence: that line.

**Tool calls (4)**
- `internal/peercli/doc.go` and a search for the old directory naming: the package doc was not in context.
- Search for readers of `FarmMachine` fields, throttle verbs and hub-peer wording: the manifest lacked `hubview/actions.go` and `reedengine`.
- Search of retired-key docs and remaining machine names: `configcli/doc.go` and `creelcli` were not in full view.
- Overview and guide wording, `checkMachine`, `farmQueue` and the trailers' test names: needed to confirm coverage and the missing trailer.

I created no throwaway repository.

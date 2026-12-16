```yaml
lens: code-scope
outcome: reported
```

**Task:** code-scope lens. I traced each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Per change**

| Change | Decision it traces to |
|---|---|
| `peerengine` record, keys, pinned ports, `Revoked` entries, `lymdirs` names | D1 (card 1) |
| Offer token, release-key check, `golang.org/x/crypto` made direct | D2 (card 1) |
| Policy file and `PolicyWrite`, `FarmPolicyDir` | D4 (card 1) |
| `gate.farm.peers` key, validation, key-name helpers, template, `configreg_test` | D3 (card 2) |
| `peercli` and its mount in `newRoot`; `sandbox_coverage` entry, `PATTERN-cli-cobra` line, overview tree | D1 and D4 (card 3); the last three are forced |
| `peer-grant` shell row, settings golden, `settings_test` counts | D1 (card 4); the golden and counts are forced |
| `Pairing.Peer`/`Origin`, `QueueReport.Refusal`, protocol 15 | D4 (card 5) |
| `farmcore` `ChoosePeer`, `Admit`, `BarNoPeer` | D3 and D4 (card 6) |
| Policy reread, per-peer cap and report, per-peer pairing and store directories, earlier-build pairing drop, `-test-policy` flags, `farmkit` | D4 (card 7); the directories, flags and kit are forced |
| Listener `RefusedSince` and down cause | D4 (card 8) |
| Sender peer choice, pairing identity, per-peer start script, one-farm rule removed, `join` due on a chosen peer | D3 and D4 (card 9) |
| `lym-state-peers` grant | D3 routing from a tent (card 9), and the two tenter entries |
| Glossary, `docs/gate-farm.md`, gate config paragraph of the overview | D1 and D3 |
| Acceptance test | D1, D3 and D4 criterion (card 10) |
| tenter v0.9.0, merge of main | Added 2026-12-16, "Require tenter v0.9.0" |
| Format commit, pair-help trim | forced |

I found no unrequested scope.

**Per decision**

| Decision | Built by |
|---|---|
| D1 | cards 1, 3, 4, 9 and the glossary. One clause is incomplete (finding 1). |
| D2 | card 1. |
| D3 | cards 2, 6 and 9. The bound is not built (finding 1). |
| D4 | cards 1, 3, 5, 6, 7 and 8. |
| Added: OSL46 (arbiter and parent) | These ask for no change. |
| Added: tenter commit 2377db0 | Superseded by the v0.9.0 entry. |
| Added: tenter v0.9.0 | Built. |

**Findings**

1. **BLOCKING, class scope:** `internal/gatecli/farmroute.go` (`listenerLeaser.Farm`).
   - **Summary:** nothing limits a run to the chosen peer's farm once the listener holds a farm, so D3's bound ("a machine outside the hub's peers never receives the hub's code") is not built. D1's "a sender offers a run only to a peer its own record approves" is only partly built.
   - **Evidence:**
     - `farmroute.go:95-103` returns whatever farm is in `record.Farms[0]`. It never compares `farm.Machine` with the call's chosen peer.
     - `farmroute.go` `farmBar` passes only `e.peer.Bar`.
     - `farmcore/listener.go:258-276` (`ListenerDrain`) drains on a moved forward only, and `gatecli/farm.go:562-567` (`farmForwardDestination`) is `""` under the default direct transport.
     - `farmssh.go:449-450` starts nothing while any farm with enough slots is connected.
   - **Case:** peer A's farm is connected. The operator revokes A on the sender, or drops A from `gate.farm.peers`, and B is chosen. The listener does not drain, A keeps the token and dials it, and the hub's tier runs still go to A.

**Outside my lens, for the other reviewers:** `docs/gate-farm.md:108` and `:517` still give the start log as `/var/lib/lymfarm/start-<hub>.log`, but it now lies in a directory per peer.

Tool calls: none.

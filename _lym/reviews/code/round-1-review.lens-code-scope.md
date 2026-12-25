```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board goal points, and each goal point back to the diff. The record has no `Added after Discussion` entries.

**Goal points**
- G1: `lym peer join <user>@<machine>` on the laptop links to the Windows machine by name.
- G2: after one join the two find each other on any shared network, also at a new address.
- G3: `lym peer list` on the Windows machine shows the machines heard.
- G4: nothing starts WSL or the farm unasked.
- G5: the announcement carries the port and host key that a login through that port meets.
- G6: the announcement shows nothing beyond what `multicast.go` announces, and hearing one links nothing.
- G7: the script's revision is carried together with any pending change.

**Per change, the decision it traces to**

| Change | Traces to |
| --- | --- |
| `windowshost.go`, `localNetworkFunctions`: socket, group join, receive, send | G1, G2, G3 |
| `windowshost.go`, `Test-Running` check in `Update-LocalNetwork` | G4 |
| `windowshost.go`, firewall rule `lym local network` | Forced by G2 and G3: inbound packets must reach the host |
| `farmFeedMode` calls `Update-LocalNetwork` | G1, G2, G3; the Idea names this feed |
| `feedHostScript` calls `Update-LocalNetwork` with port `0` | G2 and G3 on a send-only machine |
| `feedHostScript`, up to ten rounds; `feedInstallCommand`, 15-minute limit and `IgnoreNew` | Forced by G3: the socket must stay open between rounds to hear announcements |
| `feedHostScript`, early exit without `tailscale` removed | Forced by the board's case of a machine off the tailnet; `Send-Status` and `Update-DiscoveryPort` still do nothing there |
| `LocalNetworkMode`, `lym farm local-network` in `modes.go`, its refusal text | G1, G3: the handover between host and WSL |
| `hostnetwork.go`: `ExchangeWithHost`, `HostNetwork` | G1, G2, G3 |
| `hostnetwork.go`: port check, joined check | G5, G6 |
| `farmserve/peerservice.go`: `HostNetwork` chosen in WSL | G1, G3 |
| `multicast.go`: `errHiddenByWindows` and its check removed | Forced: WSL no longer uses `Multicast`, and the own-user message moved to `lastExchange` |
| `netdirs.go`: two record names | Forced by the exchange records |
| `WindowsSetupRevision` 6 to 7 | G7 |
| `windowssetup.go`: introductions, ending text, comments | Forced by the script change |
| `peerengine_test.go`, `localnetwork_integration_test.go` | Forced: they cover the changes above |
| `doc.go` files, `docs/gate-farm.md`, three `pattern/` files | Forced: they describe the changed behaviour |

No change traces to nothing.

**Per decision, the changes that build it**
- **G1:** farm feed announcement, the exchange, `HostNetwork`, the mode. It is built for a farm. A send-only machine is not announced, since no SSH port of its host leads to WSL. The board's case and title name the farm machine, and the Idea points an SSH port only on a farm, so this is no gap.
- **G2:** the socket is reopened and the addresses are read at each call; discovery's existing address handling does the rest.
- **G3:** `Read-LocalNetwork`, the stored exchange and `HostNetwork.Listen`, on both farm and send-only machines.
- **G4:** the `Test-Running` checks, no new trigger, and the farm feed's end with its window.
- **G5:** the packet's port is matched to the host's port; the host key comes from the existing `announce`.
- **G6:** the packet comes from the unchanged `announce`, and what is heard goes through the unchanged `hear`.
- **G7:** one rise to 7; a machine still on an earlier revision needs one run for both.

Own-user WSL machines stay on `--ssh`. The Idea names only the farm script and the feed task, and an own-user machine gets no Windows script. The docs and the error text both say so, so I raise no finding.

This trace covers what each change is for. It does not check that the PowerShell behaves as meant, which belongs to the code-correctness lens.

**Findings:** none.

**Tool calls:** none. No throwaway repository was created.

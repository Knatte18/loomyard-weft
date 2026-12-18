# Card 11 — offer-destination

**Create:**
- `plan:internal/peercli#offerDestination` -> `func offerDestination(d deps, record peerengine.Record, mode peerengine.Mode) (string, error)`
- `plan:internal/peercli#tailnetAddress` -> `func tailnetAddress() (string, bool)`

**Edit:**
- `internal/peercli#runOffer`
- `internal/peercli#deps`
- `internal/peercli#productionDeps`
- `internal/peercli#newCommand`
- `internal/peercli#newHarness`
- `internal/peercli#TestPeerVerbs`
- `internal/peercli#TestPeerStart`
- `internal/peercli/doc.go`

**After:**
- `10-peer-start-verb`

**Intent:** D12's offer SSH destination clause, which D11's criterion reads: an offer names the login user, the tailnet address when known, the port `lym peer start` recorded, and `lym peer offer` takes no `--ssh`.

`runOffer` with no `--ssh`, on a machine that serves (farm-user or own-user mode), names `offerDestination`: `ssh://<user>@<host>:<port>`, where the user is the farm user in farm-user mode and the operator's login name in own-user mode, the host is the tailnet address `d.tailnet` reads, else this machine's host name (`d.hostName`), and the port is the record's `SSHPort`.
A serving machine with no recorded port is refused naming `lym peer start`, which records it.
A machine in no mode offers no destination, as today.
`--ssh` stays for a destination the operator names; on a farm-user machine a port other than the record's is refused (its `SSHPort`, or, while none is recorded, the port of the destination `Record.SSH` holds), naming `lym peer start --ssh-port <port>`, since sshd's drop-in and the Windows port proxy hold the recorded one.
`runOffer`'s note that the sshd port moved goes, with its two `SetupPort` reads, since an offer no longer changes a recorded port.
A farm-user machine with no recorded port yet takes the `--ssh` destination's port as its recorded one, as `storeSetupDestination` does today, so the existing `TestPeerVerbs` rows that offer `--ssh ssh://lymfarm@…:22` before any `lym peer start` keep passing.
`tailnetAddress` runs `tailscale ip -4`, logged and waited on, bounded by a few seconds, and reports false when the program is missing or prints no IPv4 address.
`deps` gains `tailnet` and `hostName`, which `productionDeps` wires to `tailnetAddress` and `os.Hostname`; `newHarness` sets a fixed address.
`newCommand`'s offer `Long` and example drop `--ssh` as the usual form.

Tests, tier0, under 0.1 s more:
`TestPeerStart` gains the row: on a farm-user machine off WSL, after `lym peer start` the offer with no `--ssh` names `ssh://lymfarm@<harness address>:22` and the peer setup script exists; on WSL it names port 2222.
`TestPeerVerbs`: an own-user machine's offer names the operator's user; a serving machine with no recorded port is refused naming `lym peer start`; a farm-user `--ssh` with another port is refused naming `--ssh-port`.

`doc.go` says how the offer's destination is formed.

**ImpactSummary:** runOffer's destination rule changes for offers without --ssh; two seams added; only peercli's tests read the offer's destination.

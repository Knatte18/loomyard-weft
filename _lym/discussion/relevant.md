# Relevant files

- `lymnet/peerengine/record.go` `Record`, `Peer`, `Mode`, `Approve`, `ReadRecord` — the peer record that gains the role and loses the approval
- `lymnet/peerengine/doc.go` — describes the record, policy, root steps, pending offers and link line as they work today
- `lymnet/peerengine/windowssetup.go` — the Windows script and logon task whose window gains the tailnet status feed
- `lymnet/peerservice/exchange.go` `Discovery.exchange`, `Discovery.recordWhenNeeded` — the offer exchange that gains the key proof and learns peers
- `lymnet/peerservice/link.go` `Discovery.link`, `Discovery.serveLink` — opens and holds the link when both sides approve
- `lymnet/peerservice/wsl.go` `InWSL` — tells a WSL distribution and the address it listens on
- `lymnet/peerservice/doc.go` — the discovery, exchange, link and mail rules in prose
- `lymnet/tailnet/status.go` `Node`, `Status`, `Parse`, `Read` — the tailnet status, which needs the node id and a fed source
- `lymnet/farmserve/probe.go` `ProbeMachine`, `DefaultProbes` — the start probes, the swap check among them
- `lymnet/farmserve/units.go` `OwnUserServerUnit`, `PeerServiceUnit`, `UserUnits.Keep` — the systemd user units, where the swap limit goes
- `internal/peercli/doc.go` — every `lym peer` verb with its refusals
- `internal/proc/memorycap_linux.go` — how lym caps a scope with no swap today
- `cmd/lym/hubfacts.go` — reads which hubs name a peer for its offer
- `docs/gate-farm.md` — the operator's page on farms, peers, SSH, WSL and swap
- `docs/research/peer-machines-live-trial.md` — the one live trial, with the faults a new trial repeats against
- `pattern/PATTERN-peer-join.md` — the discovery, approval, farm key and root step rules this work changes
- `pattern/PATTERN-gate-farm.md` — the farm run rule and the tests that hold each clause
- `pattern/PATTERN-network-module.md` — the layers a carried farm connection must respect

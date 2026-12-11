# Card 4 — Creel's protocol carries the broker verbs to a seam

**Create:**
- `plan:internal/creelengine#Broker` -> `type Broker interface`
- `plan:internal/creelengine#BrokerPeer` -> `type BrokerPeer struct`
- `plan:internal/creelengine#VerbBrokerStart` -> `const VerbBrokerStart = "broker-start"`
- `plan:internal/creelengine#VerbBrokerList` -> `const VerbBrokerList = "broker-list"`
- `plan:internal/creelengine#VerbBrokerEnd` -> `const VerbBrokerEnd = "broker-end"`
- `plan:internal/creelengine#VerbBrokerRelaunch` -> `const VerbBrokerRelaunch = "broker-relaunch"`
- `plan:internal/creelengine#IsBrokerVerb` -> `func IsBrokerVerb(verb string) bool`
- `plan:internal/creelengine#daemon.serveBroker` -> `func (d *daemon) serveBroker(conn *net.UnixConn, req Request) error`

**Edit:**
- `internal/creelengine#Options`
- `internal/creelengine#Request`
- `internal/creelengine#Response`
- `internal/creelengine#daemon.serve`
- `internal/creelengine_test#TestDaemon_Protocol`
- `internal/creelengine/doc.go`

**Extends:**
- `docs/overview.md`

**Uses:**
- `internal/creelengine#readPeer`
- `internal/creelengine#peerProcess`
- `internal/creelengine#daemon.resolve`
- `internal/creelengine#daemon.fail`
- `internal/creelengine#Sender`
- `internal/creelengine#maxRequestBytes`
- `internal/creelengine#TestCreelStore_DeliverySeamImports`

**Intent:**
D1: the broker's requests are new verbs of creel's JSON-lines protocol on its existing socket, and the engine hands each to a seam, still importing neither reedengine nor shuttleengine.

`Broker` has one method, `Serve(verb string, peer BrokerPeer, request json.RawMessage) (json.RawMessage, error)`.
The request and answer are opaque bytes to the engine: strandbroker (cards 6 and 7) owns their shape, so the engine learns nothing of shuttle's spec or reed's records.
`BrokerPeer` carries the connecting process's `PID` from `readPeer`, the `Sender` the daemon resolved, the `GOOS`, and `Gone func() (bool, error)`, which polls the peer's pidfd as `peerProcess.gone` does.
`Options` gains `Broker Broker`; nil means a daemon that carries no broker.
`Request` and `Response` each gain `Broker json.RawMessage` (`json:"broker,omitempty"`); no other verb reads them.
The four verb constants name `start`, `list`, `end` and `relaunch`, and `IsBrokerVerb` tells them apart.

`serve` routes a broker verb to `serveBroker` before `resolve`, since the peer's pidfd must stay open while the broker reads the caller's ancestry.
`serveBroker` reads the peer, refuses one inside another hub's area as `resolve` does, resolves the sender through the same `resolveSender` call, and hands `Broker.Serve` the peer with its `Gone` poll; it closes the pidfd after the call.
It answers `Response{OK: true, Sender, Broker: answer}`, and a refusal through `fail`.
A nil `Options.Broker` is a fail-loud wiring guard: `daemonOptions` always fills it (card 9), so it refuses the verb naming the daemon's missing broker wiring, and takes no reaching test.
The request line stays under `maxRequestBytes`, 1 MiB, which the prompt of a start shares, and the daemon refuses a longer line as today.
What it lets through: a caller reaches the broker's rules; the placement and scope rules that bound it are the broker's (cards 6 and 7).

`TestCreelStore_DeliverySeamImports` keeps holding the import half unchanged.
`TestDaemon_Protocol` (tier0, about 0.3 s more) gains rows over a running daemon:
a `broker-list` request reaches a recording `Broker` with its verb, its request bytes unchanged, a peer `PID` equal to the test process's pid and a `Gone` that answers false, and its answer bytes return in `Response.Broker`;
and a `broker-list` from a peer the test's `OtherArea` puts inside another hub's area is refused before the broker is called, as the protocol test's existing other-area rows refuse other verbs.
The other-area refusal keeps a foreign hub's process from the broker, so it carries its row.
The recording broker interprets nothing: it hands back fixed bytes the engine never reads.

`doc.go` gains a Broker section: the verbs, the opaque request, the peer handed across the seam, and that the engine still reaches no pane.
`docs/overview.md`'s creelengine and creelcli lines and its creel feature entry name the broker verbs and their seam.

**ImpactSummary:** Options, Request and Response each gain one optional field; serve gains one route ahead of resolve; every existing verb's path is unchanged.

# Card 9 — pinned-loopback-dial

**Create:**
- `plan:internal/farmserve#dialer.barsLoopback` -> `func (d *dialer) barsLoopback(host, port string) bool`

**Edit:**
- `internal/farmserve#Options`
- `internal/farmserve#dialer.pass`
- `internal/farmserve_test#TestRun`
- `cmd/lym#farmServeOptions`

**Extends:**
- `internal/farmserve/doc.go`

**Uses:**
- `internal/farmserve_test#options`
- `internal/farmserve_test#pipeDial`
- `internal/peerengine#Policy.Accepts`

**After:**
- `7-pinned-forward`

**Intent:** Keep a farm's server from dialling any loopback port but the one pinned for the pairing's peer and hub (D5).
A pairing's candidates are the sender's words, so without this a peer could point the server at another peer's forward or at a service of the machine.

`pass` reads the policy and asks `barsLoopback` before it dials a candidate.
A candidate whose host is a loopback address or `localhost` is dialled only at the port the policy pins for the pairing's origin under its peer.
An unreadable policy, an unapproved peer and an origin not accepted pin nothing, so every loopback candidate is then passed over.
Another host name can still resolve to the loopback, so `pass` also checks the connection's remote address.
It closes a barred one before it sends a byte.
A passed-over candidate is logged at `Debug` like one that refuses the dial, and the loop backs off as it does now.
A pairing that arrives by handoff, from the store or through a candidates message goes through this one place.

Test servers dial listeners on free loopback ports, so `Options` gains `AnyLoopback`.
`farmServeOptions` sets it only beside `-test-root`.
What it lets through is bounded to the test-only mode, which no setup script or start names.

`TestRun` in `serve_test.go`, tier0, gains one subtest.
Its policy pins `lymdirs.PeerPortFirst` for the kit's origin, and its pairing names two other loopback addresses ahead of the pinned one.
A recording wrapper of `pipeDial` must see neither of the two dialled, and the pinned address must be.
Between them the pairing names a host that is no loopback name, whose dial returns a TCP connection to a loopback listener of the test's.
That listener must read the end of its connection with no byte before it, which shows the check of the remote address.
The existing rows name hosts that are no loopback, so they stand.
It adds under 0.1 seconds.

**ImpactSummary:** A farm server of this build reaches a sender on the SSH transport only through the pinned port; direct dials are unchanged.

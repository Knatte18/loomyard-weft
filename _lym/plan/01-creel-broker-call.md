# Card 1 — Creel's client carries a broker call and retries an absent or old daemon

**Create:**
- `plan:internal/creelengine#Client.Broker` -> `func (c *Client) Broker(verb string, request json.RawMessage, cap time.Duration) (json.RawMessage, error)`
- `plan:internal/creelengine#ErrBrokerUnreachable` -> `var ErrBrokerUnreachable error`
- `plan:internal/creelengine#unknownVerbText` -> `const unknownVerbText = "creel: unknown verb"`
- `plan:internal/creelengine_test#unknownVerbListener` -> `func unknownVerbListener(t *testing.T, socketPath, refusal string) *atomic.Int64`

**Edit:**
- `internal/creelengine#daemon.dispatch`
- `internal/creelengine_test#TestDaemon_Lifecycle`

**Extends:**
- `internal/creelengine/doc.go`

**Uses:**
- `internal/creelengine#Client.connect`
- `internal/creelengine#Client.exchange`
- `internal/creelengine#Client.Call`
- `internal/creelengine#NewClient`
- `internal/creelengine#connLostError`
- `internal/creelengine#ErrDaemonRefusal`
- `internal/creelengine#IsBrokerVerb`
- `internal/creelengine_test#rig`
- `internal/creelengine_test#newRig`

**Intent:**
D1's and D3's client step: the broker client lives in creelengine's client, and a tented verb that finds no daemon answering, or one that answers a broker verb as unknown, retries under its keep-warm cap and then fails naming the dobby and the host shell's creel start.

`Client.Broker` sends one request of `verb`, one of the four broker verbs `IsBrokerVerb` accepts, with `request` in `Request.Broker`, with the client's per-call timeout, and answers `Response.Broker`.
`Broker` runs `Call`'s own two steps itself, `connect` then `exchange`, so it can tell a failed dial from a drop after the write, which `Call` returns as the same `connLostError`.
The request bytes are the broker's own (strandbroker owns their shape), so the engine still reads none of them and imports neither reed nor shuttle.
It retries in two cases, and only these:
- `connect` itself fails, before any byte of the request is written, which it returns as a `connLostError` for a client built with a nil spawn, the only kind a tented caller builds, since a tent starts no hub daemon;
  `Broker` dials through `connect` and retries on that error alone, never on a `connLostError` from the exchange (`internal/creelengine/client.go:258`, a failed write, and `:283`, a connection closed before the answer);
- the daemon refuses the verb with text opening `unknownVerbText`, which a daemon still on the old binary answers until its binary check exits it.
Between tries it sleeps on the client's clock, one second first and doubling to the connect ceiling, never past the cap, so it wakes at most once a second (`PATTERN-daemon-wakeups`).
When the cap passes it returns an error wrapping `ErrBrokerUnreachable` that names the socket and the way forward of its case:
for no daemon answering, the prime dobby starts creel's daemon on its next tick while `shuttle.tenting` is on, or any `lym creel` verb run from a host shell, such as `lym creel inbox`, starts it;
for a daemon answering the verb as unknown, that daemon runs an older lym binary, it exits at its binary check, and the dobby's next tick starts the new one, so the way forward is calling again once it has, the dobby's own start of the daemon being what to check from a host shell if it does not.
A drop after the request was written returns at once, since a daemon that exits on a binary replace mid-request may already have acted on a `broker-start`, and a re-send could start a second run of an ungated spec with no output file.
Its error names the request as possibly served and the way forward: the run's id from the caller's list, or `lym shuttle join <id>`.
Any other refusal is returned at once, wrapped as today's daemon refusal, with no retry.
What it lets through: nothing new; the call carries opaque bytes to the broker seam strand-broker-daemon's protocol already serves, and a retry only repeats the same request.
Bound: the cap the caller passes, which a tented caller takes from the keep-warm resolver.

`daemon.dispatch`'s unknown-verb refusal builds its text from `unknownVerbText`, so the daemon and the client share the one prefix; the text a client sees is unchanged.

`TestDaemon_Lifecycle` (tier0, about 0.1 s more) gains three rows over its rig's socket and test clock:
- a broker call by a client built with a nil spawn while no daemon listens retries until the cap, sleeps no step under one second, and fails with an error matching `ErrBrokerUnreachable` that names the dobby and `lym creel inbox`;
- a broker call to `unknownVerbListener`, a test helper that listens on the rig's socket path, answers every request line with a refusal response whose error is the given text and counts the requests it read, retries to the cap when the text opens `unknownVerbText` and fails matching `ErrBrokerUnreachable` naming the older binary and the dobby's restart;
  the same listener given any other refusal text fails the call at once with `ErrDaemonRefusal` after one request;
- a broker call to a listener that reads the request line and closes the connection without answering fails the call after that one request, with no retry, and its error names the request as possibly served and `lym shuttle join`.
The real daemon knows the broker verbs once strand-broker-daemon lands, so the unknown-verb answer of an older binary comes from the helper.
The retry is what keeps a tented verb working across a daemon's binary replace, and a retry on any refusal would hold a real refusal for a whole cap, so both branches carry rows.

`doc.go` gains the broker call, its two retried cases, the possibly-served failure of a drop after the write and their way forward.

**ImpactSummary:** one new client method and its sentinel; dispatch's unknown-verb text keeps its wording through a shared constant; no existing verb's path changes.

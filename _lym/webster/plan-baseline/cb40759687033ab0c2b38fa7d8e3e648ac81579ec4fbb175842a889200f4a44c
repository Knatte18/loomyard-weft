# Card 9 — farmwire-conn

**Create:**
- `plan:internal/farmwire#MaxFrameBytes` -> `const MaxFrameBytes = 64 << 10`
- `plan:internal/farmwire#Frame` -> `type Frame struct`
- `plan:internal/farmwire#Timing` -> `type Timing struct`
- `plan:internal/farmwire#DefaultTiming` -> `func DefaultTiming() Timing`
- `plan:internal/farmwire#ErrProof` -> `var ErrProof error`
- `plan:internal/farmwire#ErrBadMAC` -> `var ErrBadMAC error`
- `plan:internal/farmwire#Conn` -> `type Conn struct`
- `plan:internal/farmwire#Handshake` -> `func Handshake(ctx context.Context, conn net.Conn, role Role, token []byte, random io.Reader, timing Timing) (*Conn, error)`
- `plan:internal/farmwire#Conn.Send` -> `func (c *Conn) Send(frame Frame) error`
- `plan:internal/farmwire#Conn.Receive` -> `func (c *Conn) Receive() (Frame, error)`
- `plan:internal/farmwire#Conn.Close` -> `func (c *Conn) Close() error`
- `plan:internal/farmwire#Mux` -> `type Mux struct`
- `plan:internal/farmwire#NewMux` -> `func NewMux(conn *Conn) *Mux`
- `plan:internal/farmwire#Mux.Register` -> `func (m *Mux) Register(runID uint32, deliver func(Frame))`
- `plan:internal/farmwire#Mux.Serve` -> `func (m *Mux) Serve(control func(Frame)) error`
- `plan:internal/farmwire#TestHandshake` -> `func TestHandshake(t *testing.T)`
- `plan:internal/farmwire#TestConn` -> `func TestConn(t *testing.T)`
- `plan:internal/farmwire#TestMux` -> `func TestMux(t *testing.T)`

**Extends:**
- `internal/farmwire/doc.go`
- `cmd/lym#unboundedWaitFiles`
- `pattern/PATTERN-daemon-wakeups.md`

**Edit:**
- `cmd/lym#testOnlyCodeAllowed`

**Intent:** Add the connection D3 and D5 describe to `internal/farmwire`.
`Handshake` runs before any other frame, with fixed-length raw writes the doc states:
each end writes its `ChallengeBytes` challenge, reads the peer's, writes its 32-byte `Proof`, reads the peer's proof and checks it against the peer's role.
Each write runs concurrently with the read of the peer's matching item, so two ends over an unbuffered `net.Pipe` never block each other.
Every read of the handshake is bounded by `Timing.Silence`, so a peer that connects and sends nothing ends the handshake with a timeout error.
A proof that fails returns `ErrProof`, closes the connection and sends nothing more, so a wrong token on either end or a reflected challenge exchanges no other frame.
`farmwire` is standard library only (D1), so it logs nothing: its callers, the server and the listener, log a failed proof without the token (D5).
A successful handshake returns a `Conn` keyed with `SessionKeys`.
A `Frame` holds its type, a run id and a body.
On the wire each frame is a fixed 17-byte header, the type (1 byte), the run id (4 bytes), the sequence number (8 bytes) and the body length (4 bytes), big-endian, followed by the body and a 32-byte HMAC-SHA256 under the sending direction's session key over the direction, the sequence number, the run id, the type and the body.
`Send` refuses a body over `MaxFrameBytes`, 64 KiB, with an error naming the cap; `Receive` refuses a header announcing more and closes.
`Receive` closes the connection and returns `ErrBadMAC` on a MAC that fails or a sequence number other than the next expected one.
`Conn` sends a `FrameHeartbeat` every `Timing.Heartbeat` (5 s) when it has sent nothing else in that time, consumes the peer's heartbeats inside `Receive`, and ends the connection after `Timing.Silence` (15 s) with no frame read.
`Timing` holds the two durations and the `After` function the waits use; production passes `DefaultTiming`, and a test passes short values and its own `After` (`PATTERN-test-speed`, time is injectable).
The heartbeat and silence wait live in `internal/farmwire/heartbeat.go`, which joins `cmd/lym#unboundedWaitFiles` and `PATTERN-daemon-wakeups.md`'s list, stating that it wakes once per heartbeat period while the connection lives and spawns nothing.
`Mux` multiplexes runs over one held `Conn` (D3): `Serve` reads frames, hands each `FrameRunData` and `FrameRunEnd` to the delivery its run id registered, and every other frame to `control`;
a run frame of an unregistered run id goes to `control` too, which decides what to log.
The 8 MiB per-run buffer is farm-tier-run's.
No card of this part registers a run, so only `TestMux` calls `Register`:
`cmd/lym#testOnlyCodeAllowed` gains the entry `internal/farmwire.Mux.Register`, whose reason names farm-tier-run as the part that adds its first production caller and removes the entry.
The var's comment admits such a temporary entry for a fabric-core chain part only, so that sentence widens to admit it for the farm parts too: farm-core-connect, farm-tier-run and farm-pair-bootstrap.
The doc gains the handshake's byte layout, the frame layout, the MAC, the cap, the heartbeat and the mux, and states that both layouts never change in a later build.

Tests, all tier0 over `net.Pipe`:
`TestHandshake` rows: matching tokens yield two `Conn`s that exchange a frame;
a wrong token held by the farm, and one held by the caller, make both ends return `ErrProof` with no frame read by either;
an end that reflects the other's challenge and proof makes the honest end return `ErrProof` with no frame sent;
a peer that sends nothing ends the handshake once the injected silence passes.
`TestConn` rows: a frame round-trips, and its bytes on the wire equal a fixed hex header, body and MAC for a fixed token, challenges and frame, since another build must read the same;
a frame whose MAC byte is flipped in transit returns `ErrBadMAC` and the connection is closed;
a replayed frame is refused;
a body over 64 KiB is refused by `Send`;
an `UpdateChunk` of `MaxChunkBytes` with the largest offset and the last flag, JSON-encoded, is a body under `MaxFrameBytes` that `Send` accepts;
a raw header the test writes to the pipe announcing 64 KiB plus one is refused by `Receive`, which closes;
under short injected timing a silent peer ends the connection and a quiet sender emits a heartbeat the peer consumes.
`TestMux` rows: two run ids' frames reach their own deliveries, a control frame reaches `control`, and a run frame of an unregistered run id reaches `control`.
They add about 0.3 s to one tier0 run.

**ImpactSummary:** Adds the connection layer to a new package, one declared-loop entry and one temporary dead-code allowlist entry; no existing code calls it yet.

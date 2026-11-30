# Card 11 — farmserve-serve

**Create:**
- `internal/farmserve/doc.go`
- `internal/farmserve/testmain_test.go`
- `plan:internal/farmserve#Options` -> `type Options struct`
- `plan:internal/farmserve#Backoff` -> `type Backoff struct`
- `plan:internal/farmserve#DefaultBackoff` -> `func DefaultBackoff() Backoff`
- `plan:internal/farmserve#DefaultSlots` -> `func DefaultSlots(threads int) int`
- `plan:internal/farmserve#BuildID` -> `func BuildID(path string) (string, error)`
- `plan:internal/farmserve#ErrRunning` -> `var ErrRunning error`
- `plan:internal/farmserve#Run` -> `func Run(ctx context.Context, opts Options) error`
- `plan:internal/farmserve#TestRun` -> `func TestRun(t *testing.T)`
- `plan:internal/farmserve#TestDefaultSlots` -> `func TestDefaultSlots(t *testing.T)`

**Extends:**
- `cmd/lym#unboundedWaitFiles`
- `pattern/PATTERN-daemon-wakeups.md`

**Uses:**
- `internal/farmwire#Handshake`
- `internal/farmwire#DecodePairing`
- `internal/farmwire#HandshakeVersion`
- `internal/gaterun#FileSHA256`

**Intent:** Create `internal/farmserve` (new), the farm side's serve mode (D1, D2, D3).
`Run` first takes an exclusive lock at `lymdirs.FarmServerLockName` in `Options.InstallDir`, before it reads anything (D2), and then writes its pid to `lymdirs.FarmServerPidName` beside it.
A lock held by another server returns `ErrRunning` wrapped with the pid that file names,
or with the lock file's path when the pid file is missing or unreadable, as in the window before the holder writes it, and in either case the way forward:
stop that server with `wsl -d Ubuntu -u root -- kill <pid>` from Windows, then start the farm again from its shortcut, which reads the pairing a newer pasted command wrote.
The start reads no pairing; the handoff to a running server is farm-pair-bootstrap's.
`Run` then reads one pairing from `Options.Pairing`, the start script's stdin, through `farmwire.DecodePairing`.
A pairing whose version is not `farmwire.HandshakeVersion` is refused naming the version field, with the way forward to paste the command `lym gate farm pair` prints from a `lym` installed beside this `lymfarm`;
the drain on another handshake version is farm-pair-bootstrap's.
`Run` stores any other pairing as `<install dir>/<pairings>/<hub>.json`, mode 0600, replacing that hub's earlier pairing.
It loads every stored pairing and holds one connection per pairing's caller, one dial loop per pairing:
a pass dials each candidate in turn through `Options.Dial`, which production fills with a `net.Dialer`, so a host name resolves at every dial (D3);
a candidate that refuses the dial, or connects and then fails `farmwire.Handshake` as `RoleFarm` for any reason, is closed, and the pass goes on to the next candidate.
Such a failure is a failed proof, `ErrProof`, logged through `internal/logger` without the token, a silence timeout or the end of the stream.
The pass ends at the first completed handshake: the farm sends `Hello` with `Options.BuildID`, `farmwire.ProtocolVersion`, `Options.Slots` and `Options.Machine`, and then serves the connection until it ends.
A `FrameCandidates` the caller sends replaces the stored pairing's candidates, so a caller whose address or port changed is reached on the next dial without a new pairing (D2, D3).
A redial after a lost connection starts at once when at least 1 s has passed since the previous dial's start, and otherwise waits out the rest of that second through `After`,
so a connection that ends right after its handshake never spins the loop faster than once a second.
A pass in which no candidate completes a handshake waits `Backoff`, from 1 s doubling to 30 s, and a completed handshake resets it to 1 s.
The 1 s floor between dial starts applies to the redial after a lost connection.
The dial loop lives in `internal/farmserve/dial.go`, which joins `cmd/lym#unboundedWaitFiles` and `PATTERN-daemon-wakeups.md`'s list: its wait runs from 1 s doubling to 30 s while no candidate completes a handshake, at least 1 s separates a lost connection's dial from the redial after it, and it spawns nothing.
`DefaultSlots` is two slots per 16 hardware threads, at least one (D6).
`BuildID` is the SHA-256 of the binary at path through `gaterun.FileSHA256`; the main passes its own executable, a read of the binary itself.
`Options` holds the install directory, the pairing reader, the build id, the machine name, the slot count, the dial function, `farmwire.Timing`, `Backoff`, the `After` the waits use and the `Now` the redial floor reads; a nil dial, after or now means production's.
The run user, the uid drop and the runner are later parts' (D8 to D11), so this part has no root step and no non-root test option.
`doc.go` states the package, the lock and pid file, the pairing store and the dial loop; `testmain_test.go` is a support file, `untagged`, whose `TestMain` calls `tmuxkit.Main`.

Tests, both tier0:
`TestRun` rows, each over a `t.TempDir` install directory, with dials answered by in-test `net.Pipe` ends that run `farmwire.Handshake` as `RoleCaller`,
and an injected `Now` that does not advance, so every redial after a loss records a 1 s floor wait:
a lock already held, with a pid file naming 4242, returns `ErrRunning` naming 4242 and the `kill` step, and leaves the pairing reader unread;
a lock already held with no pid file returns `ErrRunning` naming the lock file and the `kill` step;
a malformed pairing is refused naming the field;
a pairing of version 2 is refused naming the version field and stores nothing;
a valid pairing is stored mode 0600 and a second pairing of the same hub replaces it;
two stored pairings of two hubs are each dialled, and each caller end reads a `Hello` with the build id, slots and machine;
a dial seam that refuses every candidate makes the passes wait 1 s, 2 s, 4 s, 8 s, 16 s, 30 s and 30 s through an injected `After` that records each wait and cancels the context after the seventh;
a pass whose caller end answers with another token makes the next wait 2 s, as a failed pass, and a later pass that completes the handshake resets the backoff: its loss records the 1 s floor wait, and a following pass that connects to nothing waits 1 s again;
the first candidate's caller end answers with another token and the second's completes the handshake, so the second caller end reads the `Hello` in the same pass and the injected `After` records no wait;
the only candidate's caller end closes during the handshake on two passes, and the injected `After` records 1 s and then 2 s;
a caller end that completes the handshake and closes at once makes the injected `After` record a 1 s wait before the next dial.
`TestDefaultSlots` rows: 1, 8, 16, 24 and 32 threads give 1, 1, 2, 3 and 4.
They add about 0.2 s to one tier0 run.
The dial over a real network, the next candidate and the reconnect are tested against the real listener in card 13.

**ImpactSummary:** Adds a new package and one declared-loop entry; no existing code calls it yet.

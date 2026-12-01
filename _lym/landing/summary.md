# Farm pairing: the start script fetches lymfarm; a running server joins

One pasted command now pairs a fresh WSL2 distribution.
The start script it writes fetches, checks and starts `lymfarm`, and later starts reuse the installed server.
A new pairing, or a second start, joins a server that already runs, and none of that server's live runs is swept.

## What changes

**The start script** (`internal/gatecli/pair.go`) now carries its own run logic instead of a bare `exec`:

- It runs the installed server's `--probe` with the script's arguments.
  It execs the server's `serve` mode, with the pairing on stdin, when the probe passes and prints the pairing's handshake version.
  It then tries the kept previous binary, `lymfarm.previous` in the install directory, the same way.
- A probe that fails on the machine (exit 4) stops the script before any fetch.
  The script prints the cause and keeps the shortcut's window open until a key is pressed.
- Otherwise it fetches the server from each candidate in turn over bash's `/dev/tcp`, through the listener's bootstrap request.
  The answer goes to a temporary name in the install directory, and the script checks it with `sha256sum` against the pairing's digest and then runs its `--probe`.
  Only then does it rename the binary into place and exec it.
  An answer that fails either check is deleted, never executed as the server, and the next candidate is tried.
- The pairing is never in argv: it is a here-string on the server's stdin.

**The bootstrap request** (`internal/farmlisten/bootstrap.go`) is one text line on the listener's address: `lymfarm-bootstrap <sha256>\n`.
The listener reads each connection's opening bytes to tell the request from a farm's handshake.
It answers the request with the raw bytes of the kept binary of that digest from the hub's `lymfarm-bin` directory, and answers nothing for any other digest.
The request carries no token, so it serves only binaries a pairing of this hub named.
`lym gate farm listen` hands the listener that directory.

**The handoff socket** (`internal/farmserve/handoff.go`): the server takes its install directory's lock before anything else, then runs the start probes.
Once serving, it listens on the root-only unix socket `handoff.sock` in the install directory.
A start that finds the lock held reads its pairing and sends a `farmwire.Handoff` over that socket:

- When the running server speaks the same handshake version, it stores the pairing and starts that hub's dial loop beside its others, then answers `joined`.
  The handing start prints which server took the pairing and exits 0.
  A pairing of a hub the server already serves replaces that hub's pairing for its next dial, and the held connection and its runs go on.
- When the running server speaks another handshake version, it answers `draining`.
  It refuses every queued and later lease, and exits 0 once no run holds slots.
  The handing start waits on the lock meanwhile and then serves as any start does.
- When no socket answers within a minute of tries, the start returns `ErrRunning` as before, naming the holder's pid and the `kill` step.

**The frozen contract** (`internal/farmwire`): a start script stays on the farm machine across builds.
So the server's `serve` and `--probe` modes, the probe's exit codes 4 and 5 and the bootstrap request line are now named constants of the frozen part.
`lymfarm` and the rendered script both read them.
`HandoffAnswer` joins the frozen messages, and `DecodeHandoff` checks a handoff's pairing with the same rules as `DecodePairing`.

## Design decisions

- The start probes moved from `lymfarm`'s `main` into `farmserve.Run` through an `Options.Probe` hook.
  They run only once the lock is held, so a start that hands its pairing over runs no probe.
- The listener now sends its challenge only after a peer's opening bytes, since it must first tell a bootstrap request from a handshake.
  A real farm is unaffected: the handshake has each end send its challenge without waiting for the other's.
  The farm listener test's reflecting client therefore sends a challenge of its own first.
  It still reflects the listener's proof, which is what the role labels guard.
  Reflecting the listener's challenge is no longer possible at all.
- `lymfarm serve` and `--probe` gain a test-only `-test-handshake-version`, so a test can start a server of another handshake version and drive the drain.
- The previous binary's file name, `lymdirs.FarmPreviousServerName`, is fixed now so the start script can try it.
  No code writes it yet.
- A draining server refuses a same-version handoff that arrives during the drain, naming the way forward, rather than joining a server about to exit.
- `lymbin.InstallFarm` and `farmkit.ShortDir` give test servers a short install directory, so the handoff socket path stays under the unix socket limit.

## Tests

- `TestStartScript` (`internal/gatecli`) runs the script the install program writes against a listener on loopback.
  - A start with no installed server fetches, checks and starts it.
  - A later start reuses the installed server with no binary left to fetch.
  - A cut, crashing installed server is fetched again.
  - A machine that fails a probe stops the script with exit 4 and the cause, and fetches nothing.
  - A bootstrap answer of another digest is deleted and never executed.
- `TestHandoff` (`internal/farmserve`) starts two built servers over one install directory.
  - A second start of another hub joins the running server and exits 0, and the running server's live run, its directory and its command survive.
  - A handoff of another handshake version drains the running server, which exits once its granted lease is released, and only then does the new server connect.
- `TestServerDialsTheNextCandidateAndFollowsAMovedListener` (`internal/farmlisten`) now expects a second serve over a running server's install directory to hand its pairing over and exit 0, instead of the old exit 3.
- `TestScheduler` gains the drain row, `TestRun` (`internal/farmlisten`) the bootstrap request rows, and `TestDecodePairing` the handoff rows and the start script contract.

## Merge danger

**Door:** two-way
**Blast radius:** farm

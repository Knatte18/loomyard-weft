# farm: start script fetches lymfarm; new pairings join a running server

One pasted `lym gate farm pair` command now pairs a fresh WSL2 distro.
The start script fetches, checks and starts `lymfarm`, later starts reuse it,
and a new pairing or a second start joins the running server without sweeping its live runs.
Before, the script could only run an already installed server,
and a start that found one running exited without handing over its pairing.

## What changes

**Start script** (`internal/gatecli/pair.go`):

- It runs the installed server, or else `lymfarm.previous`, when its `--probe` passes and prints the pairing's handshake version.
- Otherwise it asks each candidate in turn, over bash's `/dev/tcp`, for the binary of the pairing's SHA-256.
  It writes the answer to a temporary file, checks it with `sha256sum` and `--probe`, and only then renames and execs it.
- An answer that fails a check is deleted, one of another digest is never executed, and the script tries the next candidate.
  When no candidate yields a good binary, it stops with the cause and a key press.
- A probe that fails on the machine, not the binary, stops the script with the cause and a key press.
  On the installed or previous server this happens before any fetch; a fetched binary's probe can stop it the same way.

**Listener** (`internal/farmlisten/bootstrap.go`):
it answers a bootstrap request on the same address as the farm handshake, with a binary the hub's farm directory keeps.

**Server** (`internal/farmserve`):

- It takes the install directory's lock first, and runs the start probes only while holding it.
- A start that finds the lock held hands its pairing over a unix socket (mode 0600) in the install directory and exits 0.
- A handoff of another handshake version makes the running server drain: it refuses queued and later leases and exits once no run holds slots.
  The handing start waits for the lock and then serves.
- Exit 3 now means the running server's handoff socket did not answer.

## Design points

- **The bootstrap request carries no token.**
  Anyone on the network who names a kept SHA-256 gets that binary.
  The script executes a fetched binary only when its digest matches the pairing.
- **The listener reads a peer's opening bytes before it sends its challenge**, to tell a bootstrap request from a handshake.
  A peer that waits for the listener's challenge first is now closed after the silence bound.
- **Start scripts outlive builds**, so the `serve` and `--probe` mode words, the probe's exit codes 4 and 5
  and the bootstrap request line are frozen in `internal/farmwire`, as is `HandoffAnswer`.
- **An installed server is reused by handshake version, not by digest.**
  A new pairing naming a newer binary of the same version does not fetch it.
- **Nothing in this change writes `lymfarm.previous`**; the script only tries it when present.
- **A pairing of a hub the server already serves** replaces that hub's for the next dial;
  the held connection and its runs continue under the old token.
- **A draining server also refuses a handoff of its own version**, and that start exits 1.
- `lymfarm` takes a test-only `-test-handshake-version` flag.

## Test coverage

`TestStartScript` (`internal/gatecli/pair_integration_linux_test.go`) runs the start script against a loopback listener:

- with no server installed, it fetches by digest and the server connects; a second start reuses the installed server;
- an installed server that fails its probe on the binary is fetched again;
- one that fails on the machine stops the script with no fetch;
- an answer of another digest is deleted and never executed.

`TestHandoff` (`internal/farmserve/handoff_integration_linux_test.go`) starts a second server beside a running one:

- a new pairing joins the running server, and a live run's directory survives;
- a pairing of another handshake version drains the server, and the new one starts once it exits.

## To check by hand

Not run on a real Windows and WSL2 pair:

- Pasting the command into PowerShell on a fresh distro, the desktop shortcut, and the fetch across the LAN.
- The production root mode of the handoff socket.
- The "Press a key to close this window." wait; the test checks the exit code and the cause only.

Points to confirm in the code and tests:

- A draining server's refusal of a handoff of its own version is covered by a test (`internal/farmserve/handoff_integration_linux_test.go`).
- The listener bound in `internal/gatecli/doc.go` allows for the bootstrap request, which passes no token proof.
- The start script and running-server paragraphs of `internal/gatecli/doc.go` match what the script and server do now.
- The handoff loops of `internal/farmserve/handoff.go` are declared in `pattern/PATTERN-daemon-wakeups.md` and `cmd/lym/daemonwakeups_test.go`.
- The handoff socket's mode 0600 is covered by a test (`internal/farmserve/handoff_integration_linux_test.go`).
- Starting the kept previous server is covered by a test (`internal/gatecli/pair_integration_linux_test.go`).
- Moving on to the next candidate after a failed answer is covered by a test (same file).
- A second handoff arriving during a drain does not stay blocked (`internal/farmserve/handoff.go`).
  The test covers one of the server's own version; one of another version is told to wait and has no test.

## Merge danger

**Door:** two-way
**Blast radius:** farm

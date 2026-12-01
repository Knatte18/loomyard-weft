```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I checked each function and branch the diff adds or changes by running one concrete case through it.

**Function and branch list**

- `probeClosedPort`:
  - Empty address: it binds a port, closes it, and the dial gets ECONNREFUSED, so it returns nil. Correct.
  - Address whose dial times out (the `hangingAddress` backlog): it reports "not refused within", with the networkingMode way forward. Correct.
  - Dial accepted: it closes the connection and reports the port as accepted. Correct.
  - Dial fails with an error other than refused or timed out (EADDRNOTAVAIL, ENETUNREACH, a malformed address): it is reported as "not refused within" with the mirrored-networking way forward. Misreported (F1).
- `closedLoopbackAddress`: a bind failure is returned and wrapped. Correct. The window between close and dial leaves a port another process can take; the accepted branch's way forward covers that.
- `probeSwaps` / `ReadSwaps`:
  - Header line alone: `Cut` leaves an empty rest, so it lists no swap and passes. Correct.
  - Empty file: no swap. Correct.
  - Neve's file: returns `/swapfile` and refuses. Correct.
  - Missing file: returns the read error. Correct.
  - An escaped name is unescaped. Correct.
- `probeInterop` / `ReadWSLConf`:
  - Missing file: the nil map lookup gives "", so it refuses with "lacks". Correct.
  - Septim's file: `interop.enabled` = "false", so it passes. Correct.
  - `Enabled = "False"  # c`: the comment is cut, quotes and spaces are trimmed, `EqualFold` matches, so it passes. Correct.
  - A key outside any section is keyed ".key" and ignored. Correct.
  - Unreadable file (EACCES): the bare read error is returned. Correct, though it names no way forward.
- `probeWindowsDrives` / `isWindowsDrive`:
  - `drivers` on 9p: index 1 is not ':', so it passes. Correct.
  - `C:\` on drvfs: refuses. Correct.
  - `C:` on 9p: refuses. Correct.
  - `1:`, `@:` and `[:`: the `|0x20` result falls outside a–z, so they pass. Correct.
  - `ext4` with source `C:`: the type is not in the map, so it passes. Correct.
- `probeNamespaces` and `launch.startInNamespaces`:
  - Root mode: one `start(false)`, then `Wait`, and both are logged. Correct.
  - Non-root mode with the nested user namespace refused (EPERM): `stderr.Reset`, then a retry with nested unset. Correct.
  - Start fails twice: the error is returned with empty stderr, and `cmd.Process` is never dereferenced because of the `err == nil` guard. Correct.
  - The runner exits 1 on a seccomp failure: the error carries the runner's stderr, which ends with `seccompWayForward`. Correct.
- `ParseRunnerArgs`:
  - `-probe` with no directory: `RunDir` is "". Correct.
  - `-probe dir`: refused. Correct.
  - No flag and no directory: refused. Correct.
- `RunInit` with `Probe`: the bind, mount, core-limit and filter steps run, then it returns 0. `initCommand` wraps fd 3 through `os.NewFile` but never uses it in probe mode. Correct.
- `launch.args`, `probeArgs` and `modeArgs`: the mode word and flags come first, then `runDir` or `-probe`. The flags still come before the positional argument, so the flag parse is unchanged. Correct.
- `runSession.startRunner` refactor:
  - The `stdin` pipe is reassigned on each attempt.
  - A failed `Start` closes its own pipe ends in the Go runtime, as it did before.
  - The return of cmd, stdin and err is unchanged.
  - The fallback log line no longer carries `dir`, which is harmless.
  - Correct.
- `PrepareRunNamespace` and `parseMountTable` moved to `Mount`: the fields map one to one, and the source is now unescaped too. Correct.
- `installRunFilter`: both error paths append the way forward. Correct.
- `ProbeMachine`:
  - All probes nil: `errors.Join` returns nil. Correct.
  - One probe fails: the result wraps `ErrMachineProbe`, so `errors.Is` holds. Correct.
  - The probes run in sequence: at most `RefuseWithin` for the port, then the namespace probe. Correct.
- `SelfCheck`:
  - Farm handshake fails: `farmwire.Handshake` closes its connection on failure (`conn.go:61`), which ends the caller's half, so `&lt;-callerDone` returns. Correct.
  - Caller fails after the farm succeeds: the deferred `farm.Close` runs. Correct.
  - `relayFrame` Receive error: the blocked Send ends when the deferred closes run. Correct.
  - Body or type mismatch: reported. Correct.
- `serveCommand`:
  - `ErrMachineProbe`: `holdWindow`, then exit 4. Correct.
  - `ErrRunning`: exit 3, as before.
  - The probes run before the lock, so a second server on a bad machine exits 4, not 3. That matches the summary's design decision.
- `probeCommand`:
  - Self-check fails: exit 5. Correct.
  - `os.Executable` fails: exit 5. Correct.
  - `ProbeMachine` fails: exit 4. The namespace probe runs this same binary, so a fault in the binary's runner mode also lands on exit 4 (F2).
  - Success: prints `HandshakeVersion` (1). Correct.
- `serveOptions`: the FlagSet is named `args[0]`, so "--probe" parses `args[1:]`; a stray positional argument exits 2. Correct.
- `renderStartScript`: `serve "$@"` stays inside the single-quoted heredoc marker line, so the pairing still goes on stdin. Correct.

**Findings**

- **F1.** LOW, class `design`.
  - Location: `internal/farmserve/probe.go`, `probeClosedPort` (diff 003, lines 401–406).
  - Summary: any dial error other than ECONNREFUSED is reported as "was not refused within &lt;d&gt;", with the mirrored-networking way forward. That includes EADDRNOTAVAIL, ENETUNREACH (loopback down) and a malformed `-test-closed-port`. Only a timeout (`os.ErrDeadlineExceeded` / `net.Error.Timeout()`) matches that cause; every other error gets a wrong cause and way forward.
  - Evidence: `.lym/burler/review-26808293/diff/003-internal-farmserve-part1.diff:401-406`.
- **F2.** LOW, class `design`.
  - Location: `cmd/lymfarm/main.go`, `probeCommand` (diff 001, lines 118–121).
  - Summary: `ProbeMachine`'s namespace probe starts this same binary in runner mode. A fault in the binary there exits 4 ("machine") instead of 5 ("binary"): an argument the runner rejects, a crash, or a `RunInit` step bug. The goal asks `--probe` to tell a bad machine from a bad binary, and exit 5 covers only the handshake self-check.
  - Evidence: `.lym/burler/review-26808293/diff/001-cmd-lymfarm.diff:108-121` and `.lym/burler/review-26808293/diff/003-internal-farmserve-part1.diff:477-499`.

**Tool calls**

1. `sed` of `initCommand` in `cmd/lymfarm/main.go` and a grep of `farmwire.Handshake`'s close and return lines. My context lacked the runner's fd 3 handling in probe mode and whether `Handshake` closes its connection on failure, which `SelfCheck`'s `&lt;-callerDone` relies on.
2. `sed` of `internal/farmwire/conn.go:60-100` and `closeOnExec`, to confirm each `Handshake` failure path closes the connection and how fd 3 is treated.

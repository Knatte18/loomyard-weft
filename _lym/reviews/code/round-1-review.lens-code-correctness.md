```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes against a concrete input and its failure cases.

**Case list**

- `farmlisten.route`: tried a peer that sends fewer than 18 bytes and closes, the exact `BootstrapRequest` opening, and a farm's 32-byte random challenge. The short peer gets a read error and is closed, the request is routed to bootstrap, and the challenge is replayed through `MultiReader` for the handshake. Correct.
- `farmlisten.serveBootstrap`: tried a kept digest, an unknown digest, a `../` digest, a line whose 65th byte is not `\n`, an empty `Binaries`, and a client that sends nothing after the opening (the silence deadline from `route` still applies). Each case either answers with the binary or closes with no answer, as intended. Correct.
- `farmlisten.hub.serve`: tried an error from `route` (it closes twice, which is harmless) and an end of ctx during a bootstrap copy (`closeOnEnd` closes `raw`). Correct.
- `farmwire.DecodeHandoff` / `checkPairing` / `IsHex256`: tried version 0, version+1, an incomplete pairing, bad JSON, and an uppercase hex digest (it passes `IsHex256`, then `os.Open` finds no file, so no answer). Correct.
- `farmserve.readNewPairing` / `checkServable`: tried a pairing whose version differs from the binary's, and a hub of `..`. Both are refused, naming the field. Correct.
- `farmserve.storePairing`: tried a missing pairings directory, which it now creates on every store. Correct.
- `farmserve.Run`, lock held: tried a joined answer, a draining answer, a refusal, and 60 failed dials.
  - Joined returns `nil, nil`, so the process exits 0.
  - Draining makes `awaitLock` return the lock, then `Probe` runs and the start serves.
  - Refusal returns an error (exit 1).
  - 60 failed dials return `ErrRunning` (exit 3).
  - The `err` shadowing inside the `if !ok` block is harmless. Correct.
- `farmserve.Run`, lock free: tried a failing `opts.Probe`. It returns before the pid file is written and the lock is released. Correct.
- `farmserve.handOff`: tried the holder ending between tries, which takes the lock as free; ctx cancelled, which returns `ctx.Err()`; and a draining answer to a second start while a first draining waiter already exists. The last case is **wrong**; see F1.
- `farmserve.sendHandoff`, `takeHandoff`, `answerHandoff`: tried no socket (dial error), a peer that never answers (30 s deadline), a version that differs (drains), the same version on a server already draining (refused), the same version for a known hub (`replace`), and a new hub (store, then `startLocked`). Correct apart from F1 and F2.
- `farmserve.awaitLock`: tried ctx ending first. The background goroutine releases a lock it takes later. Correct.
- `farmserve.listenHandoff`: tried a stale socket file (removed under the lock) and a failing chmod (the listener is closed and the error returned). Correct.
- `farmserve.serveHandoffs`: tried a ctx end (the listener closes and the loop returns quietly) and an accept error while serving (warned, and handoffs end for the life of the server). Acceptable.
- `farmserve.server.drain`: tried no holders (`idle` closes at once, then `stop`) and one holder (`idle` closes after `release`). The ordering of the answers is wrong; see F2.
- `farmserve.scheduler.grant`, `drain`, `refusal`: tried a queue of two requests with one slot free during a drain. Both are refused with `drainRefusal`, and `idleClosed` guards against a second close. Correct.
- `farmserve.dialer` (`current`, `replace`, `replaceCandidates`, `pass`): tried a handoff that replaces the pairing during a pass. The pass works on a snapshot, and both writers take `mu`. Correct.
- `serveStored` / `join` / `startLocked`: tried a join that races the end of ctx before `closed` is set. The dial loop starts on an ended ctx and returns, and `loops` is still non-zero because the handoff goroutine is counted. Correct.
- `lymfarm` `probeCommand` / `serveOptions` / `serve`: tried `-test-handshake-version` absent (it defaults to `farmwire.HandshakeVersion`) and present (the probe prints n, and the server compares against n). `ErrMachineProbe` from `opts.Probe` maps to exit 4. Correct.
- Start script `probe`: tried exit 0 with a different version printed (returns 1), exit 4 (stop, exit 4, trap removes the partial), exit 126 from a cut binary (returns 1), and empty `args` under `set -u` on bash 5. Correct.
- Start script, installed/previous loop: tried both files missing (skips to the fetch). Correct.
- Start script, fetch loop: tried a refused connect, an empty answer, a digest that differs (deleted, never probed), a fetched binary whose probe fails (deleted), a failing `mv` (removed, next candidate), and an `[::1]:port` candidate (brackets stripped). Correct.
- `renderStartScript`: tried a request with a trailing space (kept by quoting) and pairing JSON in a quoted heredoc. Correct.

**F1 — MEDIUM, design, `internal/farmserve/handoff.go:291-294`**

A second start that hands over during a drain can hang for as long as the next server runs.

Run it through: a server of version V1 is draining for a V2 start that waits in `awaitLock`. A second V2 start (the shortcut clicked again, or a new paste) hands off, and `answerHandoff` answers `Draining` again because `s.drain` returns early (`handoff.go:405-407`, `:424-426`). That start then calls `awaitLock` as well. When V1 exits, one waiter takes the lock and serves. The other stays blocked in `lock.AcquireWriteLock` (`handoff.go:332`) until that new server exits. It never retries the handoff, so its pairing never joins and its window stays open with no notice.

Fix: once `awaitLock` returns the lock after a drain, check whether a server now runs. Simpler: wait for the lock in a loop that tries a fresh `handOff` whenever the holder changes.

**F2 — LOW, design, `internal/farmserve/handoff.go:421-429` with `scheduler.go:137-139`**

`server.drain` holds `s.mu` while it calls `s.sched.drain()`. That call runs `grant()`, and `grant()` sends every queued lease refusal synchronously over its connection (`connection.go:153`, `c.send`).

A slow or stalled caller therefore blocks the handoff answer, which is bounded by the handing start's 30 s `handoffBound`. It also blocks the server's end path, which needs `s.mu` (`serve.go:238`), and every later handoff, because `serveHandoffs` handles one at a time. The handing start can then time out and retry against a server that has already chosen to drain.

Fix: call `s.sched.drain()` outside `s.mu`, or send the refusals aside as `startRun` does.

**Tool calls**

- `grep`/`sed` of `scheduler.release`/`grant` and of the `lymfarm` main serve and probe paths: I needed `release`'s call into `grant` and `main`'s exit-code mapping, which my context did not hold.
- `sed` of `scheduler.grant`'s tail and `grep` of `answerLease`'s sends: I needed to confirm whether lease answers are sent synchronously by the goroutine that calls `grant`.

```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running the diff's functions and failure paths with concrete inputs.

**List (function or branch: case run: result)**

farmwire
- `Handshake`/`exchange`: challenge read fails, silent peer, write error, ctx cancelled, wrong or reflected proof: correct.
- `Send`/`write`: body of cap+1, write error, Close during a blocked write: correct.
- `Receive`/`read`/`readWithinSilence`: length 0, cap+1, bad MAC, replay, silence, timer racing a finished read: correct.
- `heartbeats`: busy and idle periods, closed conn: correct.
- `Mux.Register`/`Serve`: unregistered run id, receive error: correct.
- `DecodePairing`: each missing or bad field, newer version: correct.
- `Proof`, `SessionKeys`, `NewChallenge`: correct.

farmserve and `cmd/lymfarm`
- `Run`: held lock, missing or stale pid file (F5), pid write failure, refused pairing.
- `storeNewPairing`/`storePairing`: path-like hub, newer version, replacement: correct (hub `/` passes the name check but stays inside the directory).
- `loadPairings`: one corrupt stored file (F4).
- `dialLoop`/`pass`/`serve`/`replaceCandidates`: all candidates refused, proof failure, lost connection, empty list, store failure, cancel: correct.
- `main`/`serve`/`holdWindow`: no args, unknown mode, ErrRunning, no tty: correct; signal while stdin is still open (F9).

farmlisten
- `Run`: held lock, register failure, bind failure, state write failure: correct.
- `accept`: cancel and defer order correct; non-cancel accept error such as EMFILE ends the listener with the error returned.
- `serve`/`greet`/`hold`/`drop`/`writeFarms`: failed proof, wrong first frame, replacement racing the old drop, shutdown: correct.
- `ReadState`/`writeState`/`NewPaths`: no record, rewrite: correct.

gatecli, farm
- `runFarmListen`: outside hub, disabled, empty address, missing or empty token: correct; short token (F8).
- `farmCandidates`/`upInterfaceAddrs`: loopback only, listing failure: correct.
- `farmStatus`/`liveListener`: no record, bind cause, dead pid: correct; reused pid (F6).
- `runFarmPair`: refusals correct; token regenerated while a listener lives (F1); listener fails after start (F2).
- `ensureFarmToken`: first call and second call correct; interrupted or concurrent write (F8).
- `keepFarmServer`: binary replaced mid-copy (F3).
- `pickListenAddress`/`writeListenAddress`: empty, free, held, taken: correct.
- `startFarmListener`: same address, moved address, start failure (F1, F2).
- `renderStartScript`/`renderInstallProgram`: CRLF, quoting, heredoc: correct.
- `renderPairCommand`: quoting and `Substring(4)` correct; install step fails (F7).

Move, seam and support
- `RunCommand` against the old inline loop (stops accumulation, marker, seams, lines, `Started`): same behaviour.
- `StrayLine` folded into `runTierChecked`, `localExecutor`, nil executor, `build.go`, renamed helpers: same behaviour.
- `checkFarmListen`/`decodeConfig`: no port, 0, 70000, name port, empty: correct.
- `ResolveFarmBinary`, `programs`/`buildCommand`/`installPrograms`, `lymbin` `BuildFarm`/`InstallFarm`/`StartFarm`, `DefaultSlots`, `runproc` spared list, landlock probe temp dir: correct.

**Findings**

F1. MEDIUM, design, `internal/gatecli/pair.go:294-312` (`startFarmListener`)
A live listener on the written address is kept even when the token has changed. The listener reads the token once at start (`internal/gatecli/farm.go:104-117`). The refusals say to remove the token file and run `pair` again (`farm.go:110`, `pair.go:206`). With a listener running, `pair` then draws a new token, sees `held`, starts nothing and prints a command whose token the listener rejects on every dial, while answering ok.

F2. MEDIUM, design, `internal/gatecli/pair.go:324-341`, `pair.go:173`
`startFarmListener` returns as soon as `cmd.Start` succeeds, so `pair` answers ok and prints the command when the listener then exits. Examples are a failed bind or register, a refusal, or `ErrRunning` from a listener that holds the lock but has not yet written its state. In that last case (two `pair` runs close together), `pair` can also write a new port while the surviving listener serves the old one. Evidence: `proc.Reap` discards the exit, and nothing reads the state after the start.

F3. LOW, design, `internal/gatecli/pair.go:234-259` (`keepFarmServer`)
The digest comes from one read of `lymfarm` and the copied bytes from a second one. A deploy renaming a new `lymfarm` in between stores binary B under digest A. The `os.Stat(kept)` shortcut then never repairs it, and a pairing names a digest the kept file does not have. Hash the bytes that are written.

F4. LOW, design, `internal/farmserve/pairings.go:58-67`, `serve.go:105-108`
One unreadable or undecodable stored pairing makes `loadPairings` fail the whole `Run`. No hub is served, including the one just paired, and the error names no way forward. The server exits 1, which does not hold the shortcut's window open.

F5. LOW, design, `internal/farmserve/serve.go:90-100`, `serve.go` `runningError`
The pid file is never removed. A second start that lands after the new holder takes the lock but before it writes its pid reads the previous server's pid and tells the operator to `kill` it as root. That pid may be dead or reused. The card expects this window to fall back to naming the lock file, which holds only when no old pid file exists.

F6. LOW, design, `internal/gatecli/farm.go:224-226` (`liveListener`), used at `pair.go:163` and `pair.go:304`
Liveness is `proc.IsRunning(record.PID)` alone. After a reboot or crash, a reused pid makes `lym gate status` report a live listener with the old farms. `pair` then treats the address as held, skips the bind test, starts no listener and reports success. The listener lock would answer this correctly.

F7. LOW, design, `internal/gatecli/pair.go:379-392` (`renderPairCommand`)
Nothing checks the exit of the piped install program. If it fails (disk full, a read-only directory), PowerShell still creates the shortcut and runs the target. An earlier pairing's `start-<hub>` then starts silently with the old token and candidates.

F8. LOW, design, `internal/gatecli/pair.go:221-229`, `farm.go:108-111`
The token file is created in place and then written. An interrupted or failed write leaves an empty or partial file behind. A concurrent `pair` that reads it in that window is told to remove a file the other run is still writing. `listen` also accepts any non-empty hex, so a file truncated to 2 digits runs the listener with a 1-byte token instead of refusing (`len(token) == 0` where 32 is required).

F9. NIT, design, `cmd/lymfarm/main.go:67-77`, `internal/farmserve/serve.go:102`
`signal.NotifyContext` takes over SIGINT and SIGTERM before `Run` reads stdin, and that read ignores the context. A `lymfarm serve` run by hand with no pairing piped in cannot be stopped by Ctrl-C or SIGTERM until stdin reaches EOF.

Tool calls: none.

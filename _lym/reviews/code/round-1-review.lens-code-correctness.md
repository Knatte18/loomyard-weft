```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I walked each changed function with a concrete case and recorded whether its result is correct.

**List: function or branch, the case run, verdict**

- `farmlisten.writeGoRoot` / `writeTree` / `writeEntry` with a dangling link, a two-link loop, an unreadable root, a `src` link that points outside the root, and a link back to an ancestor. The link cases resolve correctly. On any error the function returns before `archive.Close`, so the stream stops at an entry boundary: **wrong when combined with the farm side (F1)**.
- `farmlisten.(*hub).provision` when `writeGoRoot` fails. It logs a warning and still sends `FrameGoEnd`: **wrong (F1)**.
- `farmlisten.(*hub).provision` against a protocol-2 farm (its Hello has no `go_versions`). `sendsGo` returns true, so the whole GOROOT is streamed to a farm the listener refuses: **wasteful (F3)**.
- `farmlisten.sendsGo` with an empty version, an exact match and a near match: correct.
- `farmlisten.CallerGo` with output of other than two lines and with a failed exec: correct.
- `farmlisten.(*hub).control` FrameProvisionState with an undecodable body, a down state and a ready state, including a state arriving after drop (`h.held != held`): correct.
- `farmlisten.newRelay` / `DownReason` with Down set: correct.
- `farmlisten` socket stamping `GoVersion` when it is empty (`CallerGo` failed): the farm falls back to its PATH go. Correct.
- `farmserve.(*connection).beginProvision` with an undecodable body, an invalid version when `SendsGo` is set, a duplicate Provision, and a connection lost mid-stream (the AfterFunc closes the spool). All correct.
- `farmserve.(*connection).finishProvision` / `requestLease` / `queueLease`:
  - lease before Provision: correct.
  - lease after a failed Provision: correct.
  - cancel racing queueLease: correct.
  - several leases waiting at once: their scheduler order is lost (F5).
- `farmserve.(*machine).openGoStream` with `.incoming-1`, `../x` and `go1.26.0 X:...` as the version: refused. Correct.
- `farmserve.(*machine).storeGo` with an empty or boundary-truncated tar: it unpacks successfully and renames into place. When the target already exists without `bin/go`, it keeps that target: **wrong (F1)**.
- `farmserve.goVersions` with a version directory that lacks `bin/go`: the version is skipped. Correct on its own, but it feeds F1's loop.
- `farmserve.(*machine).provision` with nothing to install, a failed install, and a failed Go store: correct.
- `farmserve.packagesToInstall` with an empty Hello, an unparsed line, and git that is both missing and below the floor (named once): correct.
- `farmserve.(*installer).install` with an invalid name: refused before any run. Correct.
- `farmserve.(*installer).update` with the lock held throughout under the stepped clock: 61 runs and 60 waits, ending at exactly 300 s. Correct. Cancelling its context is misreported as an exit code (F2).
- `farmserve.(*installer).run` with a missing program and with a non-zero exit: correct.
- `farmserve.readInstalledPackages` with `deinstall ok config-files`, a missing file, and description continuation lines: correct.
- `farmserve.aptCause` / `namesHeldLock` over every recording: correct.
- `farmserve.findGo` with an empty version and no go on PATH, an invalid version, and a version that is absent: each is refused. Correct, but the way-forward text is false under F1.
- `farmserve.unpackStream` with `links=false` and a symlink entry: refused. Correct.
- `spool.receive` with `FrameGoEnd`, and with frames after Close: correct.
- `launch.modeArgs` / `ParseRunnerArgs` / `RunInit` / `commandsCommand` with an empty `goDir`: the default `FarmGoDir` is used. Correct.
- `prepareInstallDirs(goDir)`: correct.
- `gitexec.VersionLine` / `readTmuxLine` with a missing tool: an empty line, so the version is not parsed and nothing is installed for it. Correct as the record states it.
- Listener `serve` with a farm that vanished while a GOROOT send was blocked: `Receive` closes the conn (`conn.go:184`), so the blocked Send returns. Correct.

**Findings**

F1. BLOCKING, design. Location: `internal/farmserve/provision.go` (`storeGo`) and `internal/farmlisten/provision.go` (`provision`, `writeGoRoot`). A Go distribution whose send failed is kept as complete, and once kept it is never replaced.
- On the listener, `writeGoRoot` returns on its first error without `archive.Close`, and `provision` then sends `FrameGoEnd` anyway (`farmlisten/provision.go`, diff lines 331–336).
- Typical errors are a dangling or looping link (`os.Stat` / `EvalSymlinks` in `writeTree`) or a missing root. Each cuts the stream at a 512-byte entry boundary, or leaves it empty.
- On the farm, Go's `tar.Reader.Next` returns `io.EOF` at a block boundary, and `unpackStream` takes that as the end (`unpack.go`, the `errors.Is(err, io.EOF)` break). `storeGo` then renames the partial tree to `<goDir>/<version>`.
- If `bin/go` arrived (`bin` sorts before `src`), the farm reports the version as held and runs use a distribution missing `src` and later directories.
- If `bin/go` did not arrive, `goVersions` omits the version and the listener resends it. But `storeGo` returns nil because `os.Stat(target)` succeeds (`provision.go`: "A version the directory already holds keeps the distribution it holds"). Every run is then refused with "the farm's next connection to its caller sends it", which never happens. Recovery needs a hand deletion on the farm.
- Fix:
  - On the listener, end the stream with a failure the farm reads: no `FrameGoEnd`, or a ProvisionState-style abort that closes the spool with an error.
  - On the farm, refuse a stream that lacks tar's end-of-archive blocks or lacks `bin/go`.
  - In `storeGo`, replace a target whose `bin/go` is missing.

F2. LOW, design. Location: `internal/farmserve/provision.go`, `installer.run` / `update`. When `exec.CommandContext` kills apt-get on cancellation, the result is an `*exec.ExitError` with exit -1. `run` treats it as an answer, so `update` and `install` report "apt-get update exited -1: <last line>" instead of `ctx.Err()`. Evidence: the `errors.As(err, &exited)` branch in `run`. Fix: check `ctx.Err()` before treating an ExitError as an answer.

F3. LOW, design. Location: `internal/farmlisten/accept.go` (serve starts `h.provision` unconditionally) and `internal/farmlisten/provision.go` (`provision`).
- A farm of another protocol, which `newRelay` refuses every run, is still sent the Provision. Its Hello has no `go_versions`, so it is also sent the whole GOROOT (264M on Neve per D8) on every connection.
- Likewise, after the farm refuses the version in `openGoStream`, the listener streams the full distribution into frames the farm drops.
- Evidence: `accept.go` `provisioning.Go(func() { h.provision(held, hello) })` comes before any protocol check. `connection.go` drops GoData when `goStream` is nil.
- Fix: skip provisioning when `hello.Protocol != farmwire.ProtocolVersion`.

F4. LOW, design. Location: `internal/farmserve/provision.go` (`openGoStream`). A server killed mid-stream, whether by a crash, a SIGKILL or the machine stopping, leaves a `.incoming-*` staging directory under the Go directory, holding up to a full spooled tar plus its partial unpack. Nothing ever removes it: `goVersions` skips it and no start sweeps it. Evidence: `os.MkdirTemp(m.goDir, lymdirs.FarmGoIncomingPattern)`, whose cleanup exists only in `storeGo`'s defer. Fix: sweep `FarmGoIncomingPattern` entries at server start.

F5. LOW, design. Location: `internal/farmserve/connection.go`, `requestLease`. Each lease that arrives before the Provision ends gets its own goroutine waiting on `c.provisioned`. When the channel closes, those goroutines race into `queueLease`, so equal-priority leases reach the scheduler in arbitrary order rather than arrival order. Evidence: the `default:` branch `c.dialer.running.Go(func() { select { case <-c.provisioned: c.queueLease(...) ...`. Fix: hold the pending requests in an ordered list and drain it in order in `finishProvision`.

Tool calls:
1. Read `farmwire` `Mux.Serve`, the runner's PATH from `goBinary`, and `DefaultMountSteps`. The manifest lacked mux routing, which decides whether GoData frames reach `control`, and how the runner uses `findGo`'s result.
2. Grepped `farmwire` `Conn.Receive` for Close on error, to settle whether a GOROOT send blocked on a vanished farm deadlocks the listener's serve. The manifest lacked `Receive`.

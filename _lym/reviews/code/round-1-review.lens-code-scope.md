```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens — trace each change in the diff to the Goal points of the record, which is the answer key here since there is no plan.

**Decisions** (the Goal's "Of D2 it builds …" points, plus the record's Added after Discussion entries)

- G1 CR stripping: no change in this diff. The install program's `tr -d '\r'` was already in place, and `TestStartScript` re-asserts there is no carriage return. Built.
- G2 installed server: run its `--probe` and exec it: C5 (`startScriptRun` loop over `$server`) and C1 (the frozen `ServeMode`/`ProbeMode` constants).
- G3 the kept previous binary, tried the same way: C5 (`$previous` in the same loop) and C6 (`lymdirs.FarmPreviousServerName`). Nothing in the tree writes that file yet. I found no update path in `internal/farmserve`, `cmd/lymfarm` or `internal/farmlisten`. The Goal assigns keeping the binary to D7 under "Takes" and asks this part only to try it, so this is no gap in this diff. `summary.md` discloses it.
- G4 stop with the cause and a key press on a machine failure, before any fetch: C5 (`stop()`, and `probe()`'s `$machine_exit` branch) and C1 (`ProbeMachineExit`).
- G5 the fetch:
  - over `/dev/tcp` from the first answering candidate, to a temporary name;
  - checked with `sha256sum` and `--probe` before the rename and exec;
  - a failed answer deleted and the next candidate tried.
  - Built by C5 (the candidate loop, `mktemp`, `sha256sum`, `probe`, `mv`, `rm`) and C1 (`BootstrapRequest`).
- G6 the bootstrap request serves only binaries a pairing of this hub named: C2 (`farmlisten/bootstrap.go` `route`/`serveBootstrap`, `Options.Binaries`, the `gatecli/farm.go` wiring `farmServerBinDir`) and C1 (`IsHex256`).
- G7 the pairing handed on stdin: C5 (`exec … &lt;&lt;&lt;"$pairing"`).
- G8 the root-only handoff socket, and a start finding the lock held hands its pairing over and exits: C3 (`farmserve/handoff.go`, `serve.go` Run/`serveStored`/`join`, `dial.go` `replace` and mutex) and C4 (`lymfarm` takes the lock before the probes, via `Options.Probe`). C1 adds `HandoffAnswer` and `DecodeHandoff`.
- G9 the drain on a handoff of another handshake version, with the handing start waiting for the lock: C3 (`server.drain`, `scheduler.drain`, `awaitLock`) and C4 (`-test-handshake-version`, which the drain acceptance test needs).
- Added entry "Septim recordings for D9, D11 and the stand-ins": no change. It amends D9/D11 stand-ins, which this part's Goal does not take, so it is not this diff's to build.
- Added entry "Septim runs Ubuntu 26.04": no change. It sets the setup's apt target, which this part's Goal does not take.

**Changes → decision**

- C1 farmwire: the start-script constants, `BootstrapRequest`, `IsHex256`, `HandoffAnswer` and `DecodeHandoff` → G2–G6, G8, G9.
- C2 farmlisten bootstrap and the `Binaries` option, with the `gatecli/farm.go` wiring → G6.
- C3 farmserve `handoff.go`, the `serve.go` restructure and the scheduler drain → G8, G9.
- C4 `cmd/lymfarm`: lock before probe, the farmwire constants and `-test-handshake-version` → G8, G9, plus edits those force.
- C5 the `gatecli/pair.go` start script → G2–G5, G7. The `runningFarmNote` and `Long` help text are forced by G8.
- C6 `lymdirs.FarmPreviousServerName` → G3.
- Forced by a traced change:
  - C7: `farmkit.ShortDir` and `lymbin.InstallFarm` get a short directory, because of the handoff socket's path limit (G8).
  - C8: `docs/overview.md`, made stale by G6 and G8.
  - C9: `farmserve/connection.go` and `dial.go` switch to the `d.hub` field, because the pairing became replaceable under `mu` (G8).
  - C10: `pairings.go` splits into `readNewPairing`/`checkServable`, reused by `answerHandoff` (G8).
  - C11: `farm_integration_linux_test.go` `reflectingClient` changes, because the listener now reads the opening first (G6).
  - C12: `farmlisten/server_linux_test.go` expects exit 0 and the joined line instead of exit 3 (G8).
  - C13: `serve_test.go` `TestRun` rows (G8).
  - C14: `runningError` wording, made stale by G8.

**Findings**

None. Every change traces to a Goal point or is forced by one, and every Goal point this part takes has a change that builds it.

Tool calls:
1. grep for "previous" and "UpdateRequest" in `internal/farmserve`, `cmd/lymfarm` and `internal/farmlisten`. My context did not show whether any update path already keeps a previous binary, and G3's scope depends on that.

```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what each of the diff's changes forces outside the lines it touches, and which of those places the diff leaves wrong.

**Per change, the affected set and whether it is covered:**
- **Start script logic (`internal/gatecli/pair.go` `startScriptRun` / `renderStartScript`)**
  - Updated: the cobra `Long` text, `runningFarmNote` (its one reader, `pair_integration_linux_test.go:366`, reads it through the constant), `docs/overview.md:1014` and the test `TestStartScript`.
  - Not covered: the package doc `internal/gatecli/doc.go:384-385` still describes the old script and the old running-server behaviour.
  - Covered: `PATTERN-test-isolation.md:192,196` (start script only through `lymbin.StartFarm`); the tests do this.
- **Bootstrap request on the listener (`internal/farmlisten/bootstrap.go`, `accept.go`)**
  - Updated: the `farmlisten` doc, the `farmwire` doc, the overview line, `reflectingClient` and the `TestRun` rows.
  - Not covered: the `gatecli` package doc `internal/gatecli/doc.go:401` still says every connection must pass the proof before it is told anything.
  - Covered: `PATTERN-daemon-wakeups` already declares the `accept.go` loop, and each bootstrap answer has its own bound.
- **Handoff socket, join and drain (`internal/farmserve/handoff.go`, `serve.go`, `scheduler.go`)**
  - Updated: the `farmserve` doc, the `lymfarm` main doc and exit codes, `server_linux_test` (exit 3 changed to 0), the `TestRun` ErrRunning rows, the `lymdirs` doc line 184 and the `lymbin.InstallFarm` short directory.
  - Not covered: the record's constraint puts these files on the declared unbounded-wait list. `cmd/lym/daemonwakeups_test.go` (lines 72-75 list `dial.go`, `freespace.go`, `accept.go`, `drain.go`) and `pattern/PATTERN-daemon-wakeups.md` both lack `serveHandoffs`'s accept loop and `awaitLock`'s unbounded lock wait.
- **`farmwire` frozen contract (`ServeMode`, `ProbeMode`, the probe exit codes, `BootstrapRequest`, `HandoffAnswer`, `DecodeHandoff`, `IsHex256`)**
  - Covered: callers in `cmd/lymfarm`, `gatecli/pair.go` and `farmlisten/bootstrap.go`; the frozen-field test and the `//lym:seam` line were added. `isHex` is renamed with no reference left.
- **`farmkit.ShortDir` exported, `lymbin.InstallFarm` short directory**
  - Covered: every call site in `farmkit.go` is updated.
- **`lymdirs.FarmPreviousServerName`**
  - Covered: one reader, `pair.go:510`.
- **Commit messages:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers in the range. The directive declares no PATTERN changes.

**Findings:**

1. MEDIUM, class `consistency`, `internal/gatecli/doc.go:384-385`
   - Summary: the `gatecli` package doc still says "A farm server already running keeps its pairing until it is stopped and started again". The diff makes a running server join a handed pairing, or drain for one of another handshake version.
   - The same paragraph still says the script hands "its own arguments after the server's mode word". The script now hands them to both the probe and the serve modes, and it fetches the server when no installed one passes its probe, which the paragraph never mentions.
   - Evidence: `internal/gatecli/doc.go:384-385`, against `internal/farmserve/handoff.go:262-300` and `internal/gatecli/pair.go` `startScriptRun`.

2. MEDIUM, class `consistency`, `internal/gatecli/doc.go:401`
   - Summary: "Bound: every connection must pass that proof before it is told anything" is false now. A bootstrap request gets the kept server binary with no proof.
   - The `lym gate farm listen` paragraph also never mentions the bootstrap request.
   - Evidence: `internal/gatecli/doc.go:401`, against `internal/farmlisten/bootstrap.go:95-120` and `accept.go:serve`.

3. MEDIUM, class `scope`, `cmd/lym/daemonwakeups_test.go:72-75` and `pattern/PATTERN-daemon-wakeups.md`
   - Summary: the record's constraint "Long-lived loops in the server and listener … their files join the declared list" is not met.
   - `internal/farmserve/handoff.go` adds `serveHandoffs`, which blocks on accept for the server's life, and `awaitLock`, an unbounded wait for a drain. Neither the guard's declared list nor the pattern background's "What counts" list names them.
   - Evidence: `cmd/lym/daemonwakeups_test.go:72-75` (grep shows no `handoff.go`), `pattern/PATTERN-daemon-wakeups.md` farm entries, `internal/farmserve/handoff.go:325-347,369-383`.

Tool calls:
1. Repo-wide grep for stale phrasings of the old behaviour ("exits 3", "keeps its pairing", `storeNewPairing`/`dialLoop`, handoff socket) and for the daemon-wakeups list. The context held no search beyond the diff's own files.
2. `internal/gatecli/doc.go` lines 365-395 and a docs/pattern search for start-script mentions. The `gatecli` package doc was not in the context.
3. `PATTERN-test-isolation` start-script lines and `gatecli/doc.go` lines 395-420 (the listen paragraph). This was needed to judge the two doc hits from call 2.
4. Grep for readers of `runningFarmNote` and of exit 3, to confirm no test or doc asserts the old note or exit code.

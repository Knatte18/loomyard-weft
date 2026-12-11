```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on a concrete case.

**Cases run**
- `openSessionBusReports`, no session bus address: `getSessionBusAddress(false)` errors, so the open fails, nothing leaks, and the runner falls back to the journal. Correct.
- `openSessionBusReports`, `Auth` or `Hello` fails: the connection is closed through `errors.Join`. Correct.
- `openSessionBusReports`, session bus accepts the socket but never answers `Auth` or `Hello`: it blocks with no bound. Not correct, see F1.
- `openSessionBusReports`, `Export` fails: the connection is closed. Correct.
- `sessionBusReports.Destination` after `Hello`: `listKnownNames` puts `tracker.unique` first, so `Names()[0]` is the unique name. Correct.
- `reportInbox.Report` and `lines`, with no report or one report: an empty inbox gives (nil, false); one report gives its lines up to `end`. The mutex covers the bus goroutine against the poll. Correct.
- `runLocked`, bus open fails: target stays zero, the scripts see `destination === ""` and skip `callDBus`, and the journal is the only channel. Correct.
- `runLocked`, bus open succeeds: `defer reports.Close()` runs after the deferred unload and file removal (LIFO). It is reached only after a successful open, so nothing leaks on the early returns before it. Correct.
- `runLocked`, `ErrJournalUnreadable` wrap: this error comes only when `reports == nil`, so `busErr` is non-nil in the `%v` and `errors.Is(ErrJournalUnreadable)` still holds. Correct.
- `runLocked` with keep (arm): `arm.js` sends `armed` and `end` and so reports before the connection closes. A script that keeps running later never reports again. Correct.
- `readReport`, `reports == nil`, journalctl exits 0 with the permission line on stderr: `ErrJournalUnreadable` on the first poll. Correct.
- `readReport`, `reports == nil`, journalctl exits non-zero with no hint: the error is returned, as before. Correct.
- `readReport`, `reports == nil`, journal holds the end marker: lines are returned. Correct.
- `readReport`, `reports != nil`, journal holds `end` before the bus does: returns from the journal. Correct.
- `readReport`, `reports != nil`, journal unreadable or journalctl failing, bus report never arrives: `readJournal` turns false, the loop polls until `journalWait` and returns a bare `ErrScriptTimeout`. Not correct, see F2.
- `readReport`, ctx cancelled between polls: returns `ctx.Err()`. Correct.
- `callCapturing`, child exits non-zero: stderr is returned beside the error, so the hint is seen whatever the exit code. Correct.
- `callCapturing`, call timeout: the error becomes `ctxErr` and partial stderr is still checked. Correct.
- `execLogged`: `Stderr` is set before `Output()`, so `Output` captures nothing extra and stderr comes back in full. Correct.
- `QueryScript`, `ApplyScript` and `ArmScript` inputs: `fillScript` writes the name through `json.Marshal`, so it is escaped correctly in the JS. Each script calls `callDBus` once, with the joined lines, on `end`. That matches `ReportLines`, which splits on `\n` and reads `lym-kwinplace <runId> `. Correct.
- The three `report()` bodies are identical across `query.js`, `apply.js` and `arm.js`. Correct.
- Hint false positive: journalctl prints that exact line only when it opened no journal file at all. On such a machine the old code could not read any marker line either, so no working machine is misjudged. Correct.
- Contract test `busOnly`: journalctl returns an error with a bus channel open, so the journal is dropped and the run must end from the bus. Correct.

**Findings**

F1. MEDIUM, design, `internal/kwinplace/busreport.go:151-167` (`openSessionBusReports`), called from `internal/kwinplace/runner.go:324`.
The bus open is the one external call in a run with no time bound, and it ignores ctx.
- Evidence: godbus `Dial` uses a background context. `Auth` reads the socket with no deadline (`auth.go:54-68`). `Hello` is `conn.busObj.Call("org.freedesktop.DBus.Hello", 0).Store(&s)` with no timeout (`conn.go:383-391`).
- Every other call in the run goes through `callTimeout` and ctx (`runner.go:478-489`).
- Effect: a session bus that accepts the socket but stops answering hangs the run for good, and the run holds the per-user script lock while it hangs. Other placements then fail with `errScriptLockBusy`. Cancelling the run does not end the hang either.
- Fix: run the open under `r.callTimeout` and ctx, for example with `dbus.WithContext`, or with a goroutine plus select that closes the connection when it is given up. On timeout, fall back to the journal.

F2. LOW, design, `internal/kwinplace/runner.go:417-428` (`readReport`).
With a bus channel open, a journal that is unreadable or fails is logged only at Info and then dropped.
- If the bus report then never arrives (for example, KWin's `callDBus` does not reach the method), the run fails with a bare `ErrScriptTimeout`, and the cause is lost.
- That is exactly the issue-445 user: journal unreadable and a bus problem as well. They get the uninformative timeout the board entry asked to replace with a stated reason.
- Fix: keep the journal error and join it into the timeout error, for example `errors.Join(ErrScriptTimeout, journalErr)` or a `%w` wrap.

Tool calls:
1. Read `SessionBusPrivateNoAutoStartup`, `Hello` and `Auth` in the godbus module cache, to check how setup blocks and when it fails. The context held only the diff's call sites.
2. Read godbus `getSessionBusAddress`, to check the no-autolaunch fallback. The context lacked the library source.
3. Read godbus `listKnownNames` and `Close`, to check that `Names()[0]` is the unique name and how `Close` behaves. The context lacked the library source.

I created no throwaway repositories.

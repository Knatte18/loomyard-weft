```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes with one concrete input.

**Functions and branches, the case run, verdict**

- `kwinplace.ThisSession`: a call with no inputs gives `{os.Getenv, exec.LookPath}`. Correct; same facts as before.
- `Session.PreLaunch`:
  - `KDE_SESSION_VERSION` unset (`Getenv` returns "") fails at the first check with `"KDE_SESSION_VERSION is \"\", not \"6\""`.
  - `XDG_CURRENT_DESKTOP="GNOME:KDE"` passes, because the split contains KDE.
  - `konsole=false` gives the not-Konsole error.
  - `LookPath` failing for `journalctl` wraps the error.
  - Correct; the body is unchanged apart from the receiver.
- `Session.OpenWindow`:
  - With PreLaunch failing, it logs once and calls `launcher.Open` with separate=false, giving pid 0, placed=false.
  - With PreLaunch passing and `Open` failing at Start, it returns `(0, true, err)`. machinecli's `err != nil` branch then adds a warning and skips the hand-off.
  - Correct; same as before.
- `termwindow.Konsole`:
  - `program` "" builds a launcher whose `Open` fails at `cmd.Start` with an error.
  - `IsKonsole` is true because `separate` is set.
  - `resolve` returns what it returned before.
  - Correct.
- `kdekit.Names`: the embed glob `testdata/*.json` means `ReadDir` lists only .json files, and the extension is trimmed. Correct.
- `kdekit.Embedded`:
  - An unknown name gives a wrapped `ReadFile` error.
  - Malformed JSON gives a decode error.
  - Correct.
- `kdekit.Session`:
  - A variable not in `Env` gives "", which matches the `Getenv` contract.
  - A program not in `Programs` gives an error naming the recording.
  - An unknown name calls `tb.Fatalf`.
  - Correct.
- `kdekit.Opener`: with the PlasmaWayland recording and `konsole="/usr/bin/true"`, PreLaunch passes. `Open` starts `true --separate --workdir …`, which exits at once, and the call returns `(pid&gt;0, true, nil)`. Correct.
- `hubFixture.prime` and `newStartDeps` path:
  - `primeName` "" gives `startPrimeName`.
  - `path` "" gives `&lt;root&gt;/&lt;shortname&gt;-LYMHUB`, as before.
  - A set path keys both `byHub` and `byBoard` on the hubforge path, and `hubStart` resolves the named prime.
  - Correct.
- `newStartDeps` without `handPlacement`: `openWindows` reaches `handPlacement` only when `placing` is true, and the fixture terminal returns false, so the nil field is never called. Correct.
- `TestStart…` row `missingLym`:
  - `Spawn`'s `cmd.Start` on a nonexistent path returns an error, giving one warning per window.
  - `ReadPlaces` on an absent file returns empty.
  - The recorded hand-offs still match `want`.
  - Correct.
- `TestStart…` row `EachPlacedWindowReachesTheChild`:
  - The hand-offs are recorded with pid&gt;0, compared without pids, and each places entry is awaited until settled.
  - The test returns once both entries are settled, but the child is still running at that point. Not correct; see F1.
- `awaitSettledEntry`:
  - An entry missing or unsettled polls every 20ms; after one minute `Fatalf` runs, and `defer tick.Stop` runs on `Goexit`.
  - Correct.

**Findings**

- **F1.** Severity MEDIUM, class `design`. Location: `internal/machinecli/start_integration_test.go:169-174`, the success row's return after `awaitSettledEntry`.
  - The test treats the settled places entry as the end of the child's work, but the child keeps writing into the hubforge hub's temp tree after it settles the entry.
  - Evidence: in `flow.go:132-140`, `Place` settles the entry and then runs `afterPlace`, which is `desktophook.AfterPlacement` loading the hub config (`placewindowchild.go:92-94,113`). After that, `placeHandedWindow` calls `logger.Warn` (`placewindowchild.go:114`) and `output.Ok`.
  - The child is a real `lym`, so its durable sink is open. It arms on the first admitted record, and does `os.MkdirAll(dir)` plus `OpenFile(O_CREATE)` in `HubLogsDir(hubPath)` (`logger/sink.go:116,127`, sink dir set at `placewindowchild.go:57`). On this path that record is very likely the Warn issued after `Settle`, so the logs directory and trace file appear only after the test has seen the settled entry.
  - The subtest then returns, and `t.TempDir` cleanup runs `RemoveAll` on the hub tree while the child may still be creating that directory and file. The cleanup can fail with "directory not empty", or the child can re-create the directory after removal.
  - The child's cwd is the hub (`child.go:49`), so a child still alive at the package's end also falls to tmuxkit.Main's leftover check, which fails the package. That is a flake on a loaded machine; five runs passed here.
  - Fix: have the test wait for each child to exit before returning. For example, read the child pid from the places/runproc side, or have the wrapper record `Spawn`'s child, and poll until `/proc/&lt;pid&gt;` is gone with a deadline. Alternatively, wait for the child's trace file to be written and closed.

Tool calls:
1. `internal/logger/sink.go:95-135` and the `logger.go` doc grep: to learn when the child's durable sink creates its directory and file, which the manifest held only as line numbers.

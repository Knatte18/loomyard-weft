```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes through one concrete case.

**Per function or branch, the case run, and the verdict**

- `parseTent`:
  - `restore: [tool, ""]` is refused, which is correct.
  - No restore with no settings answers an empty `Tent`, which is correct.
  - A restore with no settings keeps `Restore`, which is correct.
  - A restore with settings answers both, which is correct.
- `runRestoreBytes`:
  - `--language none` is refused with the rows that have a restore, which is correct.
  - `--language pyhton`, a row that does not exist, gets the same "names no restore command" text. That misreports the cause (F5).
  - A kernel without Landlock is refused before anything is created, which is correct.
  - A failed `Measure` answers no fields, which is correct.
  - A failed restore answers `ErrFields` with the fields and a non-zero exit, which is correct.
- `restoreRequest`:
  - A relative dir is made absolute, which is correct.
  - A missing dir answers "is no directory", which is correct.
  - A dir that exists but `os.Stat` refuses with EACCES also answers "is no directory". The error is swallowed and misreported (F5).
  - The run directory is made before `RowTentSettings` and `LymBinary` can fail. It is removed with the process (lymtemp run dir), so nothing is left inconsistent.
- `RowTentSettings`:
  - Hub start: cacheRoot is `AgentCacheRoot(home)` and cache is `root/&lt;hash&gt;`, the same calls as before, so hub starts are unchanged.
  - Measurement: cacheRoot is runDir and cache is `runDir/agent-cache`. `{agent_cache}/npm` gives rel `agent-cache/npm`, and a bare `{agent_cache}` gives rel `agent-cache`; both are created.
  - A `~/` value whose path is missing under an empty `HOME` is left out, which is correct.
- `ShippedAgentPolicy`: the embedded policy is parsed and placeholders stay unexpanded, which is fine for the network and env reads.
- `Measure`:
  - Shipped policy has no untrusted hosts, so the host list is nil. `Enforce` is false, so the proxy is in log mode; `exceeds` returns false under log once the event is written (`budget.go:174-178`), which is correct.
  - The stage's Mkdir fails: `startErr` is set, `Shutdown` runs, `Serve` answers nil, and the error is reported, which is correct.
  - ctx is cancelled: `CommandContext` kills only the stage, and the restore under it is orphaned (F3).
  - Proxy events are summed from `close` lines alone, which miscounts what `session_bytes` counts (F1).
  - The events file sits in a directory the restore may write (F2).
- `runStage`:
  - The environment repeats names: the kept `GOTOOLCHAIN` is followed by the row's `GOTOOLCHAIN=local`. os/exec keeps the last value of a duplicate key, so the settings win, which is correct.
  - `TMPDIR` is appended last, which is correct.
  - The proxy URL port comes from the copied `Proxy`, and the policy's pointer is not changed, which is correct.
- `RunStage`:
  - A writable dir that does not exist makes `RestrictWithTCPFence` fail. The text says to run on a kernel of 7.1 or later, which misreports the cause (F4).
  - A restore killed by a signal: `ExitCode()` is -1, the stage exits 255 and the parent sees a failure, which is acceptable.
  - A missing program gives an error naming the program, which is correct.
  - Closing inherited descriptors leaves Go's CLOEXEC descriptors open, so the logger is not hurt.
- `stageArgs`: the restore goes after `--`, so arguments starting with `-` are safe, which is correct.
- `restoreRows` follows file order, and the test expects `go, dotnet, typescript`, which is correct.
- `SummarizeEvents`:
  - Empty input gives a zero `Summary`, which is correct.
  - A `close` with no `connect` goes to `NoHost`, which is correct.
  - A line that is not JSON is an error, which is correct.
  - The `close` bytes already include the CONNECT head (`server.go` tunnel: `headBytes+bytesOut`), so tunnels are summed correctly.
  - Bytes that `refused` events cover are dropped (F1).
- `BudgetEvent.Host` doc vs a `new_hosts` event: the doc does not match what the proxy writes (F6).

**Findings**

- **F1 — MEDIUM, design.** `internal/restorebytes/events.go:795-806`. `Sent` leaves out bytes the proxy counts against `session_bytes`, so the figure the report compares with the budget can come out low.
  - Evidence: tenter `internal/proxy/server.go`. `refuse()` charges the head of a refused request to the session budget (`chargeRefusal`) and writes only a `refused` event, which carries no bytes. That covers a bad port, a plain-HTTP request, an unreadable head, and with no trusted routes configured in `Measure`, every request that is not a CONNECT.
  - `tunnel()` also charges the head in `admitTunnel` before resolve and dial. When resolve or dial then fails, `refuseCounted` writes no `connect` and no `close`.
  - `SummarizeEvents` sums only `close` lines, so these bytes are missing from `Sent`, even though `session_bytes` counted them and its `budget` event can fire.
- **F2 — MEDIUM, design.** `internal/restorebytes/measure.go:962` and `:1027`. The events file is created in `req.RunDir`, and `RunDir` is passed to the stage as writable.
  - Evidence: `measure.go` `eventsPath := filepath.Join(req.RunDir, eventsFileName)` and `req.Stage(port, []string{req.Dir, req.RunDir}, ...)`; `stage.go` grants write to each writable dir.
  - The restore can therefore truncate or rewrite the events the figure is read from. tenter's `ProtectedFiles` doc says a program must not write or remove the events file.
- **F3 — LOW, design.** `internal/restorebytes/measure.go:1028`. When the verb's context is cancelled, `exec.CommandContext` SIGKILLs only the stage.
  - Evidence: `stage.go` `cmd.Run()` with no process group and no `Pdeathsig`.
  - The restore the stage started is orphaned and keeps writing the checkout and run dir after `Measure` returns and the proxy has shut down. Nothing waits on it.
- **F4 — LOW, design.** `internal/restorebytes/stage.go:1079-1080`. Every `RestrictWithTCPFence` failure gets "way forward: run on Linux with a kernel of 7.1 or later".
  - Evidence: tenter facade `Restrict` doc says it fails naming the path of a rule whose path cannot be opened; `runRestoreBytes` already ran `CheckKernel`.
  - The kernel has already passed that check by then, so the likely failure is a path that does not exist, and the advice is wrong for it.
- **F5 — LOW, design.** Two refusals in `internal/machinecli/restorebytes.go` misreport their cause.
  - Lines 463-465: a row name that does not exist is reported as "names no restore command".
  - Line 500: any `os.Stat` error, permission denied included, is reported as "is no directory", and the error itself is dropped.
- **F6 — LOW, consistency.** `internal/restorebytes/events.go:729`. The doc says `Host` "is empty for any other" budget than a per-host one.
  - Evidence: `budget.go` `admitTunnel` calls `exceeds(connection, name, budgetNewHosts, ...)`, and `exceeds`/`report` write the host when it is not empty (`budget.go:172`).
  - So a `new_hosts` event carries the host too.

**Tool calls**

1. Read tenter `budget.go` `exceeds`/`chargeSession` and the descriptor-closing code in `restrict_linux.go`: the context lacked how log mode decides and which descriptors the stage closes.
2. Read tenter `closeInheritedDescriptors` and lym `internal/logger` file opens: the context lacked whether the restriction breaks the stage's logger.

I created no throwaway repository.

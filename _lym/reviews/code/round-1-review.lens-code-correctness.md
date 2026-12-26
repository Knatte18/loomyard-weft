```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the committed diff, one concrete case per changed function or branch.

**List: function or branch, case run, result**

`lymnet/peerengine/cpushare.go`
- `ReadShareView`: no host file gives a "has not said" fault; a report 4 minutes old gives a stale fault; both correct. Corrupt `host-cpus.json`: the whole view fails (F1).
- `ThreadsNote`: asked 32 stored as 0, and 11 stored as 10: correct.
- `ParseGamingReport`: empty `held` gets a fault; a two-field CPU entry is refused; empty `cpus` is accepted: correct.
- `FormatCPUs`: nil, single number, ranges: correct.
- `takeHostShare`: nil share stores nothing; empty CPUs keep the old ones: correct. Corrupt old file: never replaced (F1).
- `wholeThreads`: -1, 0, 33 of 32, 1, 5, and no machine known: correct.
- `rememberedCPUs`: stored count above the machine's size means every CPU; empty machine gives nil: correct.
- `cpusInForce`: limit larger, smaller, not a subset, empty, overridden: the count never rises: correct.
- `parseCPUOrder`, `pickCPUs`, `coresInOrder`: 32 threads with two caches, siblings numbered apart, unknown CPUs in the order, single-thread cores: correct.

`lymnet/peerengine/gaming.go`, `policy.go`
- `SetGaming`: threads with an emptied program list; order alone; refused count leaves the record untouched: correct. A pick made after the report ran out sets no override (F3).
- `ReportGaming`: program ends, another program takes over, old report form: correct. Empty first report from a restarted feed: override lost (F2). Report expired while the program still runs: override lost (F3).
- `policyOf`: overridden drops the slot limit; not overridden keeps it: correct.

`lymnet/peerengine/windowshost.go`, read as code, not run
- C# `Cpus`, `Machine`, `Get`, `Set`: structure offsets, no sets assigned (count 0), more than one processor group: correct.
- `Get-Playing`: two listed programs, stays with the one already told: correct.
- `Read-Share`: `vmmemWSL` absent gives a fault: correct.
- `Send-Playing`, `Update-Playing`: a failed send waits for the next minute, as documented.
- `Update-Share`: a failed send is repeated by the minutely report: correct.
- `Start-Follower`, `Wait-Round`, `Stop-Follower`: follower silent, dead, faulted: correct.
- `Update-Preference`: 24 to all within one feed run is correct. All after a killed feed run: old sets stay (F4).
- `Update-LinuxCpus`, `Set-LinuxCpus`: count above Linux's CPUs, and 0: correct.
- `windowssetup.go` split into quarters: a length that is no multiple of 4 is correct.

`lymnet/farmserve`
- `followGaming`: event during the floor wait, watcher closed, unreadable record, write failure: correct.
- `runGamingFollowMode`: closed standard input ends it with 0: correct.
- `runGamingMode`: no argument, old form, `-report` alone, bad base64, bad JSON: correct.
- `ShareKeys.Press`: single keys, backspace on empty, fifth digit, Enter on empty: correct. Escape sequence holding digits (F7).
- `SliceMeter.Read`, `readUsage`: first call, calls under 500 ms apart, counter going back, missing file: correct.
- `effectiveCPUs`: slice without the file falls back to its parent; the slice missing altogether gives a false reading (F6).
- `gamingLine`: limit as large as the count but on other CPUs (F5).
- `rememberedLine`, `useLine`, `keyLines`: unknown machine, farm not serving: correct.

`cmd/lym`, `internal`
- `startFarmShare`: watch failure falls back to polling; strand takes no keys: correct.
- `press`: refused count shows a note; view error returns: correct.
- `readKeysSingly` restore: normal exit and Ctrl-C correct. Re-exec onto a new binary (F8).
- `Pane.Run` with `Wake` nil and signalled: correct.
- `gamingChangeOf`, `runGaming`: each new flag alone, and none: correct.

**Findings**

- **F1. MEDIUM, design.** `lymnet/peerengine/cpushare.go`, `takeHostShare` and `readHostShare`.
  An undecodable `host-cpus.json` stops everything and never heals. `ReportGaming` returns before it touches the record, so the count and gaming mode, slots included, stop being kept. `SetGaming` refuses every change, `--program ""` included, and the view fails. The file is only a cache of the last report, and `WriteJSON` would replace invalid JSON, but the read ahead of it fails first.
  Evidence: `cpushare.go:225-228`, `gaming.go:99-102` and `153-156`, `records.go:144-147` and `163`.
- **F2. MEDIUM, design.** `lymnet/peerengine/windowshost.go`, `Update-Playing`.
  A restarted feed run drops a pick that should hold until the program ends. With `settings` null, `Get-Playing` is skipped, so the first report names no program. `ReportGaming` then clears `GamingOn` with its `Overridden`. The next round reports the still-running game with no override, and the farm is lowered. Running the script with `on` while the farm is up triggers this.
  Evidence: `windowshost.go:207`, `287-292`, `gaming.go:159-165`.
- **F3. LOW, design.** `lymnet/peerengine/gaming.go`, `ReportGaming` and `SetGaming`.
  The override depends on the report's three-minute life, not on the program ending. After Windows sleeps longer than that with the game open, the next report names the same program, but `now.Before(before.Until)` is false and the pick is lost. A pick made in the few seconds before the host reports a started program is not marked either.
  Evidence: `gaming.go:117` and `164`.
- **F4. LOW, design.** `lymnet/peerengine/windowshost.go`, `Update-Preference`.
  If a feed run holding 24 threads is killed or crashes and the operator then picks all threads, the next run gets `limits` false with `held` null, so it never clears the old CPU sets. Linux gets every CPU, Windows keeps 24, and the window shows `THIS DIFFERS` for good while the log names no cause. `Read-Share` already shows the leftover.
  Evidence: `windowshost.go:331`, `183` (`Stop-Feeder` kills with no clean-up), `341-346`.
- **F5. LOW, design.** `lymnet/farmserve/watchshare.go`, `gamingLine`.
  With a count of 16 (CPUs 16-31) and a gaming limit of `0-15`, the window says gaming mode "has lowered it to 16 threads". The number is unchanged; only the CPUs moved.
  Evidence: `watchshare.go` `gamingLine`, last two returns; `cpushare.go` `cpusInForce`, which passes an equally large limit.
- **F6. LOW, design.** `lymnet/farmserve/watchshare.go`, `effectiveCPUs`.
  When the farm user has no process, its slice's cgroup does not exist and the reading comes from `user.slice`. The window then reports all 32 threads as the farm's Linux share and adds `THIS DIFFERS`, though the hold is set. A missing slice should read as "no farm process runs", not as a parent's figure.
  Evidence: the `fs.ErrNotExist` branch of `effectiveCPUs`; `heldLines`' comparison with `slice.CPUs`.
- **F7. LOW, design.** `lymnet/farmserve/watchshare.go`, `ShareKeys.Press`.
  Digits inside a terminal escape sequence count as typed. Delete sends `ESC [ 3 ~` and leaves `3` typed; Ctrl-Right sends `ESC [ 1 ; 5 C` and leaves `15`, which Enter then chooses. Only sequences without digits are harmless. The stray digits do show on screen.
  Evidence: the digit and `keyEscape` cases of `Press`.
- **F8. LOW, design.** `cmd/lym/farmshare.go` and `farmwatch.go`, terminal restore.
  `farmWatchCommand` leaves `Pane.Check` nil, so the pane re-execs onto a replaced `lym` through `syscall.Exec`, which runs no deferred `restore`. The new process reads the already changed mode as `before`, so its own exit leaves the terminal without echo and line input.
  Evidence: `farmwatch.go:39` and `52`, `pane.go:70-73`, `farmkeys_linux.go` `before`, `internal/selfexec/identity_unix.go:37`.

**Tool calls (1)**
- Read `internal/selfexec` function lines and `readUnlocked`/`writeUnlocked` in `lymnet/internal/records/records.go`: my context held neither the re-exec mechanism nor the handling of an undecodable record.

No throwaway repository was created.

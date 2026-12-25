```yaml
lens: code-correctness
outcome: reported
```

I ran the code-correctness lens: one concrete case per changed function, branch and error path.

**Go cases**

| Function or branch | Case run | Correct |
|---|---|---|
| `SetGaming` | nil fields; empty list; slots -1; bad CPUs; slots changed while a program runs | yes; a refusal writes nothing and an empty list drops `GamingOn` |
| `ReportGaming` | `""` with no report held; `""` with one held; a program with an empty list; missing record; failed policy write | yes; an unchanged record is not written |
| `ReportGaming` | a program just removed from the list | yes; it counts until the next 5 s look |
| `gamingPrograms` | `""`, `Game`, `d:/Games/`, `D:\`, `D:\\Games`, `Games\game`, `game*` | yes; `D:` matches the whole drive |
| `parseCPUs` | `""`, `4-2`, `-1`, `1-2-3`, `0-7,,`, `1023`, `1024` | yes |
| `GamingProgram`, `Pool` | nil report; `now == Until`; slots 0; slots above the pool; no peers | yes |
| `policyOf` and record merge | `GamingOn` set back to nil | yes; a declared key is dropped, not kept as unknown |
| `resize` callers | raise; expiry; `Now` nil | yes; `serve.go:165` sets `Now`, and `reportQueue` rereads on a policy write or a timer of at most 1 min |
| `runGamingMode` | no argument; `""`; bad base64; `Peers()` fails | yes |
| `refuseUnknownMode` | counted verbs and arguments | yes, 13 each |
| `runGaming` | strand; own-user; not in WSL; old script revision | yes |
| `runGaming` | WSL machine with no farm role | **no, finding 1** |
| `farmWatchCommand` | server not running and peer record unreadable | **no, finding 2** |
| `WatchLines`, `readPeers` | gaming on and off | yes |
| Splitting the script into thirds | length not divisible by 3; line length | yes; raw script is about 10 KB, so each part is far below 8191, and a test checks it |

**Host script cases**

| Function or branch | Case run | Correct |
|---|---|---|
| `CpuPreference.Ids` / `Set` | structure offsets 8, 12 and 14; access 0x2000; empty set gives null and 0; `OpenProcess` fails | yes, by reading |
| `CpuPreference.Set` | a CPU the machine lacks | throws; **finding 5** |
| `Get-Playing` | empty list; null `ExecutablePath`; folder entry | yes |
| `Send-Playing` | empty program (PowerShell 5.1 drops the empty argument, and the mode accepts that); exit code not 0 | yes |
| `Send-Playing` | `wsl.exe` never returns | **no, finding 4** |
| `Update-Playing` | first pass with null settings; stopped distribution | yes |
| `Update-Playing` | a report that keeps failing | **finding 6** |
| `Set-Preference` | no `vmmemWSL` with CPUs set, and with none | yes; it is retried, since `held` stays unset |
| `Update-Preference` | first pass; CPU `0` alone; list emptied while on; failed set | yes |
| `Update-Preference` | feed killed while holding a preference, then CPUs or list emptied | **no, finding 3** |
| Feed loop | `Get-Window` throws; window closed; WSL restarted | yes; a WSL restart ends the window and with it the feed |
| `ReportGaming` record write each minute | peer service with a failing farm server | **finding 7** |

**Findings**

1. **MEDIUM, design, `internal/peercli/gaming.go:59`.** `lym peer gaming` accepts a change on a WSL machine that is no farm.
   - The check is only `!inWSL || record.Mode == ModeOwnUser`, so it never asks `record.Farms()`.
   - A joined, send-only WSL machine whose feed script is current gets exit 0 and no note, because `LackingRootSteps` finds nothing lacking while `Farms()` is false. That machine runs `feed.ps1`, which has no gaming functions, so the setting never acts.
   - This contradicts the help ("on a machine that is no WSL farm with a farm user"), `peercli/doc.go`, and the refusal's own words.
   - Evidence: `internal/peercli/gaming.go:58-62`, `lymnet/peerengine/start.go:179-196`, `lymnet/peerengine/join.go:62`.

2. **LOW, design, `cmd/lym/farmwatch.go:56-58`.** An unreadable peer record is reported as an unreadable farm state.
   - `policyErr` is joined into `readErr`. With no server running and a corrupt peer record, `WatchLines` prints "The farm's state cannot be read." although the status was read.
   - It also drops the `missing` line, because `case readErr != nil` comes first. Before the diff the view said the farm is not running and why the step could not be read.
   - Evidence: `lymnet/farmserve/peerruns.go`, `WatchLines`, the `state` switch and the `!status.Serving` switch.

3. **LOW, design, `lymnet/peerengine/windowshost.go`, `Update-Preference`.** A preference left by a killed feed can stay on `vmmemWSL`.
   - `Stop-Feeder` kills the old feed with `taskkill /F`, so the clearing after the loop never runs. This happens when the Windows script is run again while the window is open, which keeps the same `vmmemWSL`.
   - If the operator emptied `--cpus` or the list before the new feed's first answer, `settings.cpus.Count` is 0 and `held` is `$null`. The condition is then false on every pass, and the farm keeps the old CPUs until WSL stops.
   - The comment "Its first call clears one that an earlier run of the feed may have left" is false in that case.
   - Evidence: `windowshost.go`, `Update-Preference` and `Stop-Feeder`; `gaming.go`, `ReportGaming`, which returns no CPUs with an empty list.

4. **LOW, design, `lymnet/peerengine/windowshost.go`, `Send-Playing`.** The new `wsl.exe` call has no time bound.
   - `Send-Status` bounds its own call at 50 s. A hang in `Send-Playing` stops the single feed loop: no tailnet status, no discovery port check, and a held CPU preference is not cleared when the window closes.
   - `Test-Running` and `Get-Address` were already unbounded, so this widens an existing risk.
   - Evidence: `windowshost.go`, `Send-Playing` against `Send-Status`.

5. **LOW, design, `lymnet/peerengine/gaming.go`, `parseCPUs`.** A CPU number the machine lacks is accepted and fails out of sight.
   - `--cpus 900` is stored with exit 0. On the host, `CpuPreference.Set` throws on every 5 s pass, and the only trace is one line in `farm.log`.
   - Meanwhile the verb shows the program as `running` and the farm window says gaming mode is on, with no CPU preference set.
   - Evidence: `gaming.go` (`highestCPU = 1023`); `windowshost.go`, `Set` and `Invoke-Logged`.

6. **LOW, design, `lymnet/peerengine/windowshost.go`, `Update-Playing`.** A failing report is retried every 5 s with no backoff.
   - `$gaming.told` is set only after `Send-Playing` succeeds. While the call fails and the program differs from `told`, each pass spawns `wsl.exe` twice. With the distribution stopped it spawns once per pass.
   - The new text in `pattern/PATTERN-daemon-wakeups.md` says the 5 s look "spawns nothing until the listed program that runs changes".
   - Evidence: `windowshost.go`, `Update-Playing`.

7. **LOW, design, `lymnet/peerengine/gaming.go`, `ReportGaming`.** While a listed program runs, the minutely record write resets the peer service's backoff.
   - Each report writes a new `Until`, so the record changes every minute. `RunPeerService` treats that as an operator's change and calls `Discovery.Kick()` and `keeper.retry()`.
   - `retry` clears `failures` and `next`, so a failing farm server start or release install is tried every minute instead of backing off to 15 minutes, during the game.
   - Evidence: `lymnet/farmserve/peerservice.go` (events branch), `lymnet/farmserve/serverkeeper.go:26`, `:134-149`.

**Tool calls**

- `windowshost.go` byte count: the size of the split script was not in context.
- `dialAll`, `dialSSHPeers`, `UpdateJSON` and the `serverTry*` constants: these are one hop past the record write.
- `staleSetupReason`, `Record.Farms`, the `opts.Now` default and the `wsl` seam: callees of the changed code that the manifest lacked.

I created no throwaway repository and changed no file.

```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the goal points of the board entry (code-scope lens). The record has no `Added after Discussion` entries.

**Changes, and the decision each traces to**

| Change | Traces to |
| --- | --- |
| `peerengine/gaming.go` settings, change and parsing; `Record.Gaming` | one setting group with list, CPUs and slots, read on the farm machine alone |
| `lym peer gaming` verb: `peercli/gaming.go`, `cli.go` | the same; it is the only way to set the group. The strand refusal follows PATTERN-peer-join. |
| `running` in that verb's output | the setting group; it reads the state the farm window also needs |
| `ReportGaming`, `Record.GamingOn`, `lym farm gaming` mode, `GamingMode` | the script tells `lym` in the distribution to change the slots |
| Three-minute limit on a report | "the farm gets its CPUs and slots back" |
| `PolicyGaming`, `Policy.Pool(now)`, `Record.Pool(now)` | run slots offered while it is on; 0 means no change |
| `resize` callers in `peers.go`, `servedhub.go`, `serve.go`; `viewcli/farm.go`; clock in `rig_test.go` | forced by the `Pool` signature |
| `farmGamingFunctions`: `Get-Playing`, `Update-Playing` | the script looks at running programs every few seconds |
| `CpuPreference`, `Set-Preference`, `Update-Preference`, clearing at the feed's end | `SetProcessDefaultCpuSets` on `vmmemWSL` with no WSL restart; CPUs given back |
| Feed loop split into 5-second and one-minute work, `Invoke-Logged` | forced by the "every few seconds" look |
| Third script variable, `WindowsSetupRevision` 6 | forced by the longer host script |
| `PeerStatus.Gaming`, the `WatchLines` line, `farmwatch.go` | the farm window says when it is on and which program caused it |
| Tests in `peercli`, `peerengine`, `peerruns_test.go` | forced by the changes above |
| `docs/gate-farm.md`, `docs/overview.md`, the `doc.go` files, PATTERN-daemon-wakeups, PATTERN-peer-join | forced; they describe the new verb, loop and mode |

No change traces to nothing.

**Decisions, and what builds each**

| Goal point | Built by |
| --- | --- |
| List of program names or folders | `gamingPrograms`, `Get-Playing` |
| Preferred CPUs, empty means every CPU | `parseCPUs`, `Update-Preference` |
| Run slots, empty means no change | `Policy.Pool` |
| Empty list: nothing changes, nothing watched | `ReportGaming` returns no CPUs and `Get-Playing` returns early. The one-minute settings read remains, which is how a later change is noticed. |
| Ends when no listed program runs; CPUs and slots return | `ReportGaming` with no program, `Update-Preference`, the policy rewrite |
| Runs that hold a slot finish | existing `scheduler.resize`, which leaves holders alone |
| Farm window names the program | `WatchLines` |
| Script looks, sets CPUs and tells `lym` | the feed mode and `lym farm gaming` |
| CPUs as a preference on `vmmemWSL`, no WSL restart | `CpuPreference` |
| No full-screen or GPU detection, exception list, per-program settings or schedule | none of these is in the diff |
| Check first: set and clear shown on Septim | No diff content builds this, and none is asked for. `_lym/landing/summary.md`, "Checked on Windows", claims both succeeded on a 32-CPU machine running Process Lasso. It does not name Septim, and neither commit message holds the evidence. |

**Considered and not raised**

- `--slots` above the pool has no effect (`policy.go`, `Policy.Pool`). The entry's brief says "fewer run slots", so this fits.
- A folder must lie on a drive letter, so a network folder is refused with a way forward (`gaming.go`, `drivePathPattern`). The entry does not ask for network folders.
- The gaming line is left out while no farm server runs (`peerruns.go`, `WatchLines` returns early). The view then has no farm for gaming mode to limit.

**Findings:** none from this lens.

**Tool calls:** none. **Throwaway repositories:** none.

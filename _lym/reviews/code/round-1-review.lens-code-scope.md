```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the goal points of the board entry (lens code-scope). The record has no `Added after Discussion` entries and no rulings.

**Decisions (goal points under `### Wanted`)**
- G1: one window, opened at logon, that holds WSL up and shows the farm's state at all times.
- G2: its first line says whether the farm is up, and that closing the window stops the farm.
- G3: it shows the connected machines and what runs for them, as `lym farm watch` does, and says plainly when there is none of either and when no server runs.
- G4: a failing watch never ends the hold on WSL.
- G5: a machine set up today gets the window by the step `lym peer start` names as lacking.

**Per change**

| # | Change | Traces to |
|---|---|---|
| 1 | The logon step opens `lym farm - keep open`, unminimized, running `sh farm-window.sh` (`windowssetup.go:48-50`) | G1 |
| 2 | Shell loop `farmwindow.go`, its path and name (`dirs.go`, `netdirs.go`), its write in `WriteRootSteps` (`setup.go:107`) | G1, G4 |
| 3 | `Dirs.State` quote and line-break check (`windowssetup.go:165`) | forced by 1, which carries that path |
| 4 | Step 8 closes the two earlier windows (`windowssetup.go:139-142`) | G1 ("one window") and G5 |
| 5 | Hub check, `HubRecords`, `HubPathKey`, `hubRecordsPattern` and their test removed | forced by G1: the window opens on every farm machine, so nothing reads them |
| 6 | `WindowsSetupRevision` 2 to 3 | G5 |
| 7 | `-window` flag, `FarmWindowWarning`, `farm.go` dispatch, usage text in `modes.go` | G2 |
| 8 | `WatchLines` and `PeerStatus` replace `PeerRunLines` and `ReadPeerRuns`; new lines for each state | G2, G3 |
| 9 | "It starts when a linked machine next sends it a run." (`peerruns.go:164`) | G3: detail on the not-running state, window only |
| 10 | `connected` field, `peerLinks`, `keepPeerRuns` signal, `begin` in `dialer.serve` | G3 |
| 11 | `newDialer` becomes a method of `server` | forced by 10, which adds one more shared dependency |
| 12 | `hubview` and `viewcli` readers | forced by 8 |
| 13 | Plain `lym farm watch` shows the new lines too | G3 ("as `lym farm watch` does"): one shared view |
| 14 | `earlierHoldCommand` split out of `earlierKeeperHoldArgs` | forced by 4 |
| 15 | Script comments and the closing `Ready` line reworded | forced by 1 |
| 16 | Docs, package docs and `pattern/` edits | forced by 1, 2, 4, 8 and 10 |
| 17 | Test changes | forced by 1, 2, 4, 5, 8 and 10 |

No change traces to none.

**Per decision**
- G1: changes 1, 2, 4, 5.
- G2: changes 7, 8. While the view itself fails, the script's first line says the state is not shown yet, plus the closing warning.
- G3: changes 8, 9, 10, 13. For a server of an earlier build the connected line is left out, because its record does not name peers; `summary.md` says so.
- G4: change 2.
- G5: changes 4, 6, plus the existing `LackingRootSteps` path (`start.go:170`). `Start` writes the window script and the Windows script in the same call (`setup.go:103-115`), so the window's script exists before the step is named.

Every goal point is built. A WSL machine in own-user mode gets no window, since it never gets the Windows script (`start.go:125`). That limit predates the diff, and the goal concerns the machine the Windows script sets up.

**Findings**

None.

**Tool calls**

None made.

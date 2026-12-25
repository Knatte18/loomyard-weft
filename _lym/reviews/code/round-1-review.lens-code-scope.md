```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the decision record's goal points (lens code-scope).

**Goal points.** The record has no `Added after Discussion` entries and no rulings.

| Goal point | Built by |
|---|---|
| G1. Nothing registered starts WSL or the farm at a logon, a Windows start or on a timer | C1, C3, C4 |
| G2. One script starts WSL and the farm, and turns them on and off | C2 |
| G3. One double-click, and the setup script makes it | C2 |
| G4. The start does what the logon task did: window, SSH port, discovery port | C2, only partly (finding 1) |
| G5. The feed works while the distribution runs and never starts it | C2, C3. The gap between the check and the call is stated in `summary.md` |
| G6. Once the operator stops WSL, it stays stopped | C1, C2 (`Stop-Feeder` before `--shutdown`), C3 |
| G7. A run removes the earlier tasks and triggers | C1, C5 |
| G8. `docs/gate-farm.md` says how to start and stop, and drops the return at logon | C6 |
| N1. A `--send` machine's feed and discovery step do not start WSL | C3 |
| N2. Check that `wsl.exe --list --running` starts nothing before relying on it | No change shows it (finding 2) |
| N3. The held task `wsl-lan-announce` changes the same script | Information only, nothing to build |

**Changes**

| Change | Traces to |
|---|---|
| C1. `taskRemovalStep`; the logon task and feed registration are dropped for a farm | G1, G6, G7 |
| C2. `farm.ps1`, the shortcut, the on, off and feed modes, `farmStartStep` | G2 to G6 |
| C2a. 30-second waits for both addresses (`8ca9ba8b7`) | G4. The old task also waited for tailscale |
| C2b. The farm window opens only when both ports are set (`8ca9ba8b7`) | None; it changes G4 (finding 1) |
| C3. `feed.ps1` and an elevated minutely task that also repoints the discovery port | G5, N1. The port move and elevation are forced by dropping the logon task |
| C4. New bullet in `PATTERN-gate-farm.md` | G1, the operator's decision as a standing rule |
| C5. `WindowsSetupRevision` 5 | Forced by G7 |
| C6. `docs/gate-farm.md`, `docs/overview.md` | G8, or forced by C1 to C3 |
| C7. `restartWSLStep`, `FeedWayForward`, comments in `netdirs.go`, `sshwords.go`, `farmwindow.go`, `doc.go`, `setuprecord.go` | Forced: they named the removed task |
| C8. `PATTERN-daemon-wakeups.md`, `PATTERN-lym-files.md` | Forced by C2 and C3 |
| C9. Log renamed `logon.log` to `farm.log`; `sshRulePrefix` keeps the old rule name | Forced by dropping the logon task |
| C10. Test changes, including `97f829670` | Forced by C1 to C3 |

I found no unrequested change apart from C2b.

**Findings**

1. **MEDIUM, scope, `lymnet/peerengine/windowshost.go`, `farmOnMode`.** The start no longer does what the logon task did when the discovery port cannot be set.
   - G4 asks that the start "does what the task `lym farm logon` does today: the window, the SSH port and the discovery port".
   - The old `farmLogonCommand` opened the window first, and its comment says each step "leaves the later steps running" (`005-lymnet-peerengine-part2.diff`, lines 52 to 55).
   - The new script runs the window and feed steps only behind `if(-not $global:failed)` (`004-lymnet-peerengine-part1.diff`, line 425).
   - Example: `tailscale` is installed but signed out. `Wait-Address 'tailscale'` throws after 30 seconds, so no window opens, although WSL runs and the SSH port is set. The old task held such a farm up, reachable on the SSH port.
   - The same state cannot be turned off with the shortcut. The off branch needs `Get-Window` (line 399), so a second double-click tries the start again.
   - Neither the board entry nor a ruling asks for this gate. Only the writer's `summary.md` and commit `8ca9ba8b7` argue for it.
   - Fix: open the window once WSL's address and the SSH port are set, and report a discovery-port failure without blocking it. Correct the matching sentences in `docs/gate-farm.md` and `doc.go`, and the step order in the test.

2. **LOW, decision, `lymnet/peerengine/windowshost.go`, `hostFunctions` (`Test-Running`).** The branch does not show the check that N2 asks for.
   - The entry says `wsl.exe --list --running` "is expected to start none; check that before relying on it".
   - `Test-Running` relies on it, and its comment states "which starts none" as fact (`004-lymnet-peerengine-part1.diff`, line 340).
   - The only support is a sentence in `_lym/landing/summary.md` citing WSL's published source with no file or version. The same file says none of the PowerShell has run on Windows. No commit message mentions the check.
   - Fix: defer to the run's parent, who can run the command against a stopped distribution on the Windows host, or accept the source reading.

**Outside my lens:** `PATTERN-daemon-wakeups.md` still gives the tailnet read as "up to ten minutes, from 5 seconds doubling to 60 seconds", while the code waits 30 seconds and retries every 2.

Tool calls: none. I created no throwaway repository.

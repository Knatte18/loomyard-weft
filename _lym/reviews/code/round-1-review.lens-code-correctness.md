```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over `dd1c69214..HEAD`. I traced everything by reading the code and ran nothing. No part of the Windows script can be executed here.

**Cases run**

| Function or branch | Case | Result |
| --- | --- | --- |
| `runFarm` | `lym farm` with no mode: `ModeArgs` returns `[]string{}, true` | **wrong**: `args[0]` panics (finding 1) |
| `runFarm` | `watch`; `watch -window`; `watch x`; `watch -window x`; `serve …` | correct: the first two draw the view, and the unknown forms reach the usage refusal |
| `farmWatchCommand` | `PeerDirs` fails; SIGINT; binary replaced | correct: exits 1 with the cause; exits 0; re-execs with the same argv, so `-window` stays |
| Farm window script | `lym` missing; exit 0; crash; Ctrl-C during the watch and during `sleep`; SIGQUIT | correct: the loop goes on, and the trap is a handler, so child processes keep the default signal action |
| Farm window script, delay | a watch that runs for days and then fails after earlier failures | the wait starts at the old delay, at most 60 s, since only exit 0 resets it; harmless |
| `renderFarmWindowScript` | a quote in the lym path and in the opening text | correct |
| `checkWindowsSteps` | `State` with `"` or a line break; with `'` | refused; doubled for PowerShell |
| Logon step, open the window | window open; not open; script file missing | correct: kept; opened; `sh` fails and `cmd /c` ends, so no process with the title remains |
| Windows script step 8 | new window absent | correct: throws, exits 1, the old windows stay and no record is written |
| Windows script step 8 | new window present; both old windows with their `cmd`, `powershell` and `wsl` processes | correct: the pattern starts at `-d`, so the spacing after `wsl.exe` does not matter; step 8's own process is excluded by `$PID`; the new window does not match |
| `WriteRootSteps` | write of the window script fails | correct: the error is returned before the Windows script is written |
| `WritePeerRuns` | no peers (`[]`); directory missing | correct: writes `[]`, not null; returns the error |
| `ReadPeerStatus` | no record; dead server; broken record beside a live one; record without `connected` | correct |
| `ReadPeerStatus` | two live records, one without `connected` and one with `[]` | **wrong** (finding 4) |
| `WatchLines` | serving with nil, empty and filled `Connected`; read error with and without a live server | correct |
| `WatchLines` | not serving, because the server could not write a record | **wrong** (finding 2) |
| `WatchLines`, window | no server, on a machine whose peer setup script has not run | **wrong** (finding 3) |
| `peerLinks` | two connections of one peer; ending the last one; `StatusDir` empty, so nobody reads `changed` | correct: counted per connection; the entry is deleted; the send never blocks |
| `keepPeerRuns` | signal during a write; failed write; both channels ready at the server's end | correct: written again next round; retried at the next change; the last write is the empty record |
| `dialer.serve` | Hello send fails at once; `d.pairing` replaced while serving | correct: `begin` and `end` pair up on the name captured at the start |
| `newDialer` | `root` nil; empty peer name | correct: no stores; `checkServable` refuses an empty name earlier |

**Findings**

1. **MEDIUM, design**, `cmd/lym/farm.go:26`: `lym farm` with no mode word now panics with an index out of range.
   - `ModeArgs` returns `args[1:], true` for a bare `farm` (`lymnet/farmserve/modes.go:103-104`), and `main.go:90-91` passes that empty slice on.
   - The old condition checked `len(args) == 1` first. The new one reads `args[0]` before any length check.
   - The operator gets a Go stack trace in place of the refusal that lists the modes (`modes.go:249-250`).
   - Fix: test `len(args) > 0` before reading `args[0]`.

2. **LOW, design**, `lymnet/farmserve/peerruns.go:152-153`: the view says "The farm is not running: no farm server runs on this machine." whenever no record exists, also when a live server failed to write one.
   - `ReadPeerStatus` skips a missing record without an error (`peerruns.go:113-115`).
   - `keepPeerRuns` only logs a failed write (`peerruns.go:313-321`).
   - `docs/gate-farm.md` names such a machine: one whose peer setup script ran before the status directory was one of its steps.
   - The old text made the same claim, but this line is now the window's main statement.
   - Fix: when the farm-user status directory is missing, say that the state is unknown and name `lym peer start`.

3. **LOW, design**, `lymnet/farmserve/peerruns.go:163-164`: "It starts when a linked machine next sends it a run." is false on a newly set up machine until the peer setup script has run.
   - Step 6 of the Windows script opens the window before step 10 prints the peer setup script to run (`windowssetup.go:131-132`, `152-153`).
   - Until that script runs, the farm machine refuses the login that would start the server (`docs/gate-farm.md`: "A farm machine whose peer setup script has not run holds no line for the key, so it refuses the login").
   - Fix: qualify the sentence, for example "once this machine's setup steps have run".

4. **NIT, design**, `lymnet/farmserve/peerruns.go:129-134`: with two live servers, one of an earlier build without `connected` and one with an empty list, the view says "No machine is connected." although the first server's peers are unknown.
   - It needs both serving modes live at once on different builds, so it is rare.
   - Fix: leave `Connected` nil when any live record lacks the field.

**Tool calls**
- One search for `&server{` and `&dialer{` literals, `DecodePairing` and `pairingKey`: my context did not show whether another constructor leaves `links` nil, or whether a pairing's peer name is checked.
- One read of `peers.go` and `pairings.go`: `DecodePairing` does not check the peer name, so I needed the place that does.

I created no throwaway repository.

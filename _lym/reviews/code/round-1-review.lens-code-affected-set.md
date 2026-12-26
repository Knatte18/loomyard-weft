```yaml
lens: code-affected-set
outcome: reported
```

Task: review what the diff forces outside the lines it touches (lens `code-affected-set`).

## List: per change, the affected set

1. **`Record.Share`, `ShareSettings`**
   - Covered: `ReadRecord`, `updateRecordAndPolicy`, `GamingChoice`, `runGaming`, `ReadShareView`. The peer service's `differsInGamingReportAlone` still treats a changed count as an operator change.
   - Not covered: the doc of `Leave` in `block.go` (finding 2).
2. **`GamingState.Overridden` and policy slots**
   - Covered: `Policy.Pool`, the farm server's `admit` and `serve`, `internal/viewcli/farm.go:68`, `farmserve/doc.go`.
   - Not covered: the `running` output of `lym peer gaming` and its doc (finding 3).
3. **`SetGaming` and `ReportGaming` signatures**
   - Covered: every caller (`peercli/gaming.go`, `farmshare.go`, `modes.go`, tests).
4. **`GamingWatch.CPUs` now means the CPUs in force, and `Limits` is new**
   - Covered: the new host script. An earlier script applies the CPUs only while a program runs, so it still works.
   - Not covered: the doc of `GamingSettings.CPUs` (finding 4).
5. **`lym farm gaming -report` and `gaming-follow`**
   - Covered: the `modes.go` doc and usage text, `sshwords.go`, the host script, `peerengine/doc.go`, `unboundedWaitFiles`, `gate-farm.md`.
6. **Host script, four variables, revision 9**
   - Covered: `windowssetup.go`, `decodeHostScript`, the 8191-character check, the `wsl.exe` call check. The `start_test.go` rows use the constant.
   - Not covered: the doc of `farmHostScript` and one sentence of `peerengine/doc.go` (finding 5).
7. **`host-cpus.json`**
   - Covered: `netdirs`, `Dirs.HostSharePath`, the record helpers with a lock beside the file. PATTERN-lym-files is met.
8. **`PeerStatus.Gaming` and its `WatchLines` line removed**
   - Covered: `farmwatch.go`, `peerruns_test.go`, `gate-farm.md`, `overview.md`. No other reader exists.
9. **`Pane.Wake`**
   - Covered: `doc.go`, the pane test. Nil is safe for the other panes.
10. **`--threads` and `--cpu-order`**
    - Covered: help, `peercli/doc.go`, `gate-farm.md`, `overview.md`.
    - Not covered: the two refusals of the verb (finding 6).
11. **PATTERN files**
    - Covered: `PATTERN-peer-join` and `PATTERN-daemon-wakeups` are updated. No PATTERN change is declared, and no index line of `PATTERN.md` goes stale.
    - Not covered: `PATTERN-test-stand-ins` against the new kit file (finding 1).
12. **Stencils and commit messages**
    - No stencil is touched. The commits carry no trailer, and none is needed: the task is no bug fix, and no commit claims a measurement.

## Findings

1. **BLOCKING if the handler reads the rule strictly, otherwise MEDIUM; `design`; `lymnet/testkit/farmkit/hostcpus.go:14`**
   - **Summary:** `TwoCacheHost` writes a Windows host's CPU listing by hand, and `HostReport` wraps it as the host script's report. Tests of three packages use them.
   - **Rule:** `pattern/PATTERN-test-stand-ins.md`, "Something outside the repository", says of a stand-in for the operating system: "What it answers is recorded from the real thing, never written by hand." The rule also asks for a source beside each recording and a contract test. Its list "The network module's boundaries" names no Windows host.
   - **Evidence:** `hostcpus.go:14-37`; uses at `internal/peercli/cli_test.go:484`, `lymnet/farmserve/watchshare_test.go:44` and `peerengine_test.go`.
   - **Doubt:** the listing may pass as input data in a format `peerengine` itself parses, as built `tailnet.Status` values do for `tailscale`. The run also has no Windows machine to record from. A fix could build the parsed `HostShare` values, or state this boundary in the pattern file.

2. **LOW; `consistency`; `lymnet/peerengine/block.go:42`**
   - **Summary:** the doc of `Leave` lists what stays after a leave, and omits the new thread count, which also stays.
   - **Evidence:** `block.go:42-43` lists the pool, the RAM root size, the gaming settings and the disk root settings. The body never clears `next.Share`, which is declared at `record.go:122`.

3. **LOW; `consistency`; `internal/peercli/gaming.go:95`**
   - **Summary:** while a chosen count overrides gaming mode, `lym peer gaming` still names the program as `running`, and nothing in the output says that gaming mode changes nothing.
   - **Evidence:** `peercli/doc.go` says `running` is "the program that has it on, empty while it is off". `Policy.GamingProgram` (`policy.go:131`) ignores `Overridden`. The farm window does say "Gaming mode waits" (`watchshare.go`, `gamingLine`).

4. **LOW; `consistency`; `lymnet/peerengine/gaming.go:37`**
   - **Summary:** the comment on `GamingSettings.CPUs` still says "empty means every CPU". An empty list now means no limit beyond the remembered count.
   - **Evidence:** `cpushare.go`, `cpusInForce` returns `remembered` for an empty limit. The help and `gate-farm.md` were changed to "no limit".

5. **NIT; `consistency`; `lymnet/peerengine/windowshost.go:54`**
   - **Summary:** the doc of `farmHostScript` says the feed mode "keeps gaming mode" and omits the thread count. `peerengine/doc.go:147` likewise says the hold is lifted when the script "first reads gaming mode's settings", though those settings now include the count.
   - **Evidence:** `windowshost.go:50-54` against the updated comment at line 186, and `doc.go:142-147`.

6. **NIT; `consistency`; `internal/peercli/gaming.go:71-78`**
   - **Summary:** `--threads` on a machine that is no WSL farm is refused with a text about gaming mode alone, which the operator did not ask for.
   - **Evidence:** both refusals open with "gaming mode is kept by the Windows script", and the verb now also sets the thread count.

## Tool calls

1. A search for every remaining mention of gaming mode, the watch view and the farm modes: the manifest covered only the named files.
2. `block.go` around `Leave`, the full `peerengine/doc.go`, and uses of `Pane` and `Wake`: my context held only the diff's hunks of them.
3. The peer service's watch setup and the users of the peers directory: the context held only the second half of the loop.
4. The rest of `PATTERN-test-stand-ins.md` and the users of `farmkit`: the earlier output was cut off.

I created no throwaway repository.

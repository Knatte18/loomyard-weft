```yaml
lens: code-affected-set
outcome: reported
```

Task: review code-affected-set, meaning everything the diff's changes force outside the lines it touches.

**List: per change, the set found**

1. **`WindowsSetupRevision` 4 → 5, `statusFeedRevision` stays 4**
   - Covered:
     - `staleSetupReason` and `LackingRootSteps` name a revision 4 record as lacking.
     - `MissingFarmStep` and `cmd/lym/farmwatch.go` follow from that.
     - `start_test.go:243` and `383-393` hold with any revision.
     - `FeedsStatus` stays true at revision 4 for `awaitsWindowsScript` and `list.go` `feedWayForward`, which is right for production.
   - Not covered: `internal/peercli/join_test.go:610-622` (finding 1).
2. **`FarmLogonTask` removed, `FarmShortcutName` added**
   - Covered: `probe.go` `restartWSLStep` and its four uses, `FeedWayForward` in `discovery.go`, and every `schtasks` line in `docs/gate-farm.md`. No test asserts the old wording.
3. **Tailnet wait changed from 10 minutes with 5 to 60 second backoff, to 30 seconds with a try every 2 seconds**
   - Covered: `docs/gate-farm.md` and the test's `AddSeconds(30)`.
   - Not covered: `pattern/PATTERN-daemon-wakeups.md:218-221` (finding 2).
4. **Feed source: a farm is fed by its host script while the window is open, another machine by the task**
   - Covered: `docs/gate-farm.md`, `docs/overview.md`, `PATTERN-lym-files.md`, `PATTERN-gate-farm.md`, the feed bullet of `PATTERN-daemon-wakeups.md`, `peerengine/doc.go`, `setup.go`, `sshwords.go`, `netdirs.go`, `farmserve/doc.go` and `modes.go`.
   - Not covered: `pattern/PATTERN-peer-join.md:39-40` (finding 3) and the `FeedsStatus` doc comment (finding 4).
5. **`logon.log` → `farm.log`, and the firewall rule name kept**
   - Covered: the search found no other reader.
6. **Farm window opened by the shortcut**
   - Covered: the `farmwindow.go` text, `netdirs.go`, `docs/gate-farm.md` and `PATTERN-lym-files.md`. `setup_integration_test.go` does not depend on it.
7. **Declared PATTERN changes, stencils**
   - None are declared, and the search found no stencil that mentions the task or the feed.
8. **Commit trailers**
   - Both `Loosened-Check` trailers name the test they loosen and match its hunks. Both `Root-Cause` trailers name a defect that their commit changes.

**Findings**

1. **BLOCKING, design, `internal/peercli/join_test.go:611`.** The revision bump breaks the premise of the WSL join case.
   - The test calls `ranWindows(peerengine.WindowsSetupRevision - 1)` under the comment "The script of an earlier revision feeds no tailnet status". That now writes revision 4.
   - `FeedsStatus` is true for revision 4 (`lymnet/peerengine/setuprecord.go:24,53-55`), so `awaitsWindowsScript` returns false (`internal/peercli/join.go:204-206`).
   - `finishJoin` then readies the machine without `scriptsOnly` (`join.go:617`), and `readyMachine` runs `keepAndStart` (`internal/peercli/start.go:170`).
   - The test still requires `len(neve.systemd.Calls) == 0` (`join_test.go:619-620`), so by this trace it fails, or at the least no longer tests the awaiting path.
   - I did not run it, because forks may run no gate. The handler can confirm with `lym gate test ./internal/peercli`.
   - Fix: have the case write a revision below the feed's first one, such as the literal 3. Leave `statusFeedRevision` at 4.
   - The rubric leaves a plain failing test to the verify gate. The stale premise is the finding here.

2. **MEDIUM, consistency, `pattern/PATTERN-daemon-wakeups.md:218-221`.** The entry the diff rewrote states the old wait.
   - It says "for up to ten minutes, from 5 seconds doubling to 60 seconds".
   - `Wait-Address` stops at `addressWaitSeconds = 30` and sleeps a fixed 2 seconds (`lymnet/peerengine/windowshost.go`, `farmFunctions`). `docs/gate-farm.md` says 30 seconds.
   - Fix: drop the bullet, since a 30 second deadline makes this no unbounded wait, or state the real bound and cadence. WSL's address goes through the same loop.

3. **LOW, consistency, `pattern/PATTERN-peer-join.md:39-40`.** "The WSL bound" still says the service "reads its host's status from a file a scheduled task writes each minute".
   - On a farm no scheduled task exists now; `farm.ps1 feed` writes it, and only while the window is open.
   - The diff fixed the same sentence in `PATTERN-lym-files.md:158` but not here.
   - Fix: say that a script on the host writes it each minute while the distribution runs.

4. **NIT, consistency, `lymnet/peerengine/setuprecord.go:52`.** The `FeedsStatus` doc says the script on record "registered the feed".
   - A farm's script registers nothing now. The diff changed the same wording to "sets up" at line 23 and in `doc.go:138`.
   - Fix: write "set up the feed".

**Tool calls (4)**

1. A tree-wide search for feed, task and logon wording outside `lymnet/peerengine`'s Windows files. My earlier search output was truncated.
2. `internal/peercli/join.go:60-190` and the callers of `awaitsWindowsScript`. My context held only that function's body.
3. The uses of `WindowsSetupRevision - 1` and `statusFeedRevision` in tests, the `PATTERN.md` entry, and the end of the join test. This was to find every test that depends on the bump.
4. `internal/peercli/start.go:120-215`, `finishJoin`, and the harness in `cli_test.go`. This was to follow the join path one hop further, to the systemd calls.

I created no throwaway repository.

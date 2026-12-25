```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning what the diff's changes force outside the lines they touch.

**Affected set per change**

1. **`Policy.Pool(now)` / `Record.Pool(now)` signature.** Covered.
   - Callers: `peers.go:117`, `servedhub.go:160`, `serve.go:327`, `viewcli/farm.go:68`, `peerengine_test.go`.
   - `Options.Now` defaults at `serve.go:165`. The test constructors set it: `rig_test.go:55`, `:109`, `:202`.
2. **New record keys `gaming` and `gaming_on`.**
   - Covered: `policyOf`, `ReadRecordPolicy`, own-user mode, and `internal/records`' merge of unknown keys.
   - Not covered: `Leave`'s doc comment (finding 3).
3. **The peer record is now written each minute while a program runs.**
   - Readers of the change event: `RunPeerService`, then `serverKeeper.retry` and `Discovery.Kick`. Not covered (finding 2).
   - Each farm connection's policy watch (`connection.go:194-203`) also wakes. It tolerates the write.
4. **New policy key `gaming`.** Covered: the farm server's reader and `farmserve/doc.go`'s Policy section.
5. **`WindowsSetupRevision` 6.** Covered: `start.go:180`, `windowssetup.go:238`, and the `start_test.go` and `join_test.go` rows, all through the constant. The peer script's `revision=5` assertion is a different constant and still holds.
6. **Third script variable.** Covered: the writer, the installer, the batch comment and `decodeHostScript`. The 8191-character line check in `peerengine_test.go` covers every line, the new one included.
7. **`lym farm gaming` mode.** Covered: `RunMode`, its doc and the unknown-mode refusal.
8. **Feed loop rhythm.** `PATTERN-daemon-wakeups` is updated, but its text and its Backoff rule do not hold on a failure (finding 1).
9. **`WatchLines` and `PeerStatus.Gaming`.**
   - Covered: `farmwatch.go`, `peerruns_test.go`, and the gaming section of `gate-farm.md`.
   - Not covered: other descriptions of the view (finding 4).
10. **`lym peer gaming` verb.** Covered: `cli.go`, `doc.go`, the strand-refusal row, `overview.md`, `gate-farm.md`, `PATTERN-peer-join`. My search for the sibling verbs `slots`, `ram-root` and `keep-off` found no other verb list that needs it.
11. **Stencils, declared PATTERN changes and trailers.** The diff changes no stencil, the directive declares no PATTERN change, and the commits carry no trailer that needs judging.

**Findings**

1. **BLOCKING, design: `lymnet/peerengine/windowshost.go`, `Update-Playing`.** A report that does not get through is retried every 5 seconds with spawned processes and no backoff.
   - `told` is set only after `Send-Playing` succeeds. While `program` differs from `told`, each 5-second pass runs `Test-Running` (`wsl.exe --list`). When the distribution runs, it also runs `wsl.exe … farm gaming`.
   - This happens when the distribution is stopped with the window still open, or when the call keeps failing, after the listed program starts or ends.
   - `pattern/PATTERN-daemon-wakeups.md`, "The rule", Backoff: "A wake that spawns a process or captures a pane doubles its wait from a base to a named ceiling while nothing changes".
   - The sentence the diff adds to that file, "which spawns nothing until the listed program that runs changes", is also untrue in this state.
   - The severity follows the directive that a violated constraint is BLOCKING. The practical cost is small.
   - Fix: after a failed or skipped report, wait for the next minutely pass or back off, and keep the PATTERN sentence true.

2. **MEDIUM, design: `lymnet/peerengine/gaming.go`, `ReportGaming`.** The minutely record write defeats the farm server keeper's backoff.
   - While a listed program runs, each report moves `Until` and so rewrites the record.
   - `RunPeerService` treats every record event as a change to act on: it calls `Discovery.Kick()` and `keeper.retry()` (`lymnet/farmserve/peerservice.go`, the event case).
   - `retry` sets `fresh`, and `keep` then clears `failures` and `next` (`serverkeeper.go:147-149`).
   - A server that fails to start is so retried about every minute instead of backing off to `serverTryCeiling`, 15 minutes (`serverkeeper.go:24-26`).
   - It is also warned about each time, against "A failed step is warned about once per episode" (`serverkeeper.go:139`).
   - The kick also starts a dial round each minute to every peer with no open link, SSH destinations included (`discovery.go:315`, `sshlink.go:87`).
   - Fix: keep the report out of the file whose change means the operator acted, or have the service ignore a change of `gaming_on` alone.

3. **LOW, consistency: `lymnet/peerengine/block.go:42`, `Leave`.** Its doc comment lists what stays: "Blocks, kept-off rows, the pool, the mode and the SSH port stay". The gaming settings and the last report now stay too, and the comment does not say so. The RAM root size was already missing from that list.

4. **LOW, consistency: the other descriptions of the farm view.** They list what `lym farm watch` shows and omit the new gaming line:
   - `docs/gate-farm.md:521-524`, "Watching what a machine runs for its peers"
   - `docs/overview.md:298`
   - the `lym farm watch` paragraph of `RunMode`'s doc in `lymnet/farmserve/modes.go`

   Only the new gaming section and `farmWatchCommand`'s comment mention it.

**Tool calls (5)**
1. Searched for the sibling verbs `slots`, `ram-root` and `keep-off` across the repository, because the manifest held no list of places that name the peer verbs.
2. Searched for the setup revisions, `lymscript` and `tailnet-feed`, to find tests and docs that assert them.
3. Searched the docs and hub view for the pool and the feed's rhythm, and read `gate-farm.md:360-376` and `hub-view.md:225-250`, which I had not read.
4. Searched for `Options`/`servedHub` constructors and `Now`, the keeper's wait constants and the dial functions, one hop beyond the manifest.
5. Read the rule section of `PATTERN-daemon-wakeups`, `Leave`, `LiftFailedRelease` and part of `start.go`. My context held only the PATTERN file's list of waits and none of `Leave`.

I created no throwaway repository.

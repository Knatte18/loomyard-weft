```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each thing the diff changes, check what else calls, reads, asserts or documents it.

**Affected set, per change**

1. **`Down` now ends the server only on an empty listing or an `IsNoServer` error, and leaves it up on any other listing error** (`serverlock.go:54-60`).
   - `DownResult.EndedServer` doc (`lifecycle.go:63-64`): updated. Covered.
   - Package doc invariants (`doc.go:44-47`): updated. Covered.
   - `Down` doc (`lifecycle.go:877-879`): updated. Covered.
   - Caller `reedcli/up.go:143`: it waits for the watchdog to leave its loop only when `EndedServer` is true, and it assumes "Down already wrote the stop". Not covered: any listing error that is not a no-server error now skips both the stop and that wait (finding 1).
   - Watchdog contract (`reedcli/watchdog.go:188-193`): it says the normal last-`down` case is an error, not an empty list. It also says a rule telling a no-server error from a transient one cannot be built on Windows, citing `proctree_windows.go:3`. The new rule depends on telling exactly those apart. Not covered (findings 1 and 2).
   - Package doc note on async kill-server (`doc.go:270-271`): says no probe tells "no server" from "server dying asynchronously". Down's new branch relies on that distinction. Not covered (finding 2).
   - `doc.go:199` ("Down writes DiscoverStopMarker … before kill-server"): still true. Covered.
   - Tests: the new rows `NoServerAnswersTheListing` and `ListingFails` are in `lifecycleplan_test.go:58-59`. Every assertion of the removed `TestDown_WritesTheDiscoverStopWhenTheSessionListingFails` is still pinned, including the touch-after-stop check (`lifecycleplan_test.go:164-171`). Covered.
   - Other `IsNoServer` callers (`pairteardown/reedsession.go:31`, `battencli/cancelcmd.go:564`, `serverpanes.go:99`, `remotecontrol.go:64`): the function is unchanged. Covered.
   - `docs/` and `PATTERN.md`: nothing describes `Down`'s listing rule. No member.

2. **Hub-wide server lock in `Geometry.LogsDir`** (`serverlock.go:18-35`).
   - `Geometry.LogsDir` doc: updated. Covered.
   - Every geometry builder sets `LogsDir` per socket scope: `hubgeom.go:136`, `standalonegeom/reedgeom.go:50`, `tmuxrec/session.go:140`, `enginefixture_helper_test.go:45`. Covered.
   - Nothing that sweeps `LogsDir` matches `reed-server.lock`: `pruneServerLogsLocked` needs a `tmux-*` prefix (`lifecycle.go:143-165`), and `logger.SweepDir` needs `traceFilePattern` (`retention.go:115`). Covered.
   - `lock.refuseTrackedTree`: the path sits under `.lym/logs`, so it is not refused (`tracked.go:77-81`). Covered.
   - `PATTERN-lym-files`: the lock sits under `.lym`, uses the `lock` package, and its file name is a named constant. Covered.
   - `PATTERN-daemon-wakeups`: the blocking flock is not a polling loop and matches the op lock. No member.

3. **Teardown moved out of `lifecycle.go`, ratchet lowered to 1278.** `wc -l` gives 1278, so the ratchet entry matches. Covered under `PATTERN-file-length`.

4. **`BootArea` doc passage** (`doc.go:30-31`): matches the code. The boot holds both locks around `BootArea` at `lifecycle.go:384-388` and `482-485`. Covered.

5. **Commit message** (fcdc82ccf): its `Root-Cause:` trailer names the defect the diff removes. It has no `Pattern-Departure:` or `Loosened-Check:` trailer, and the removed test's assertions survive in the new row. The directive declares no PATTERN changes. Covered.

**Findings**

1. MEDIUM, design.
   - Location: `internal/reedengine/serverlock.go:57`
   - Summary: the new "only `IsNoServer` ends the server" rule misreads `Down`'s normal last-session case. Killing the last session makes tmux exit by itself; reed does not set `exit-empty`. A listing that races that exit fails with `server exited unexpectedly` or `lost server`, which `IsNoServer` does not match. `Down` then skips the discover stop and the socket-file removal, reports `EndedServer=false`, and `reedcli/up.go:143` skips its watchdog wait.
   - The `ListingFails` row pins `lost server`, the message of a server that has gone, as a failure that must leave the server up.
   - On Windows the CLI cannot tell a no-server error from any other, so the error branch never ends the server there.
   - Evidence: `probe.go:118-119`, `reedcli/watchdog.go:188-193`, `proctree_windows.go:3`, `reedcli/up.go:143-144`, `lifecycleplan_test.go:59`.

2. LOW, consistency.
   - Location: `internal/reedengine/doc.go:270`
   - Summary: two docs the diff leaves untouched now contradict `Down`'s new rule, which classifies listing errors as "no server" versus anything else:
     - the package doc says no probe tells "no server" from "server dying asynchronously";
     - `sessionsAreIdle`'s comment says such a rule cannot be built on Windows.
   - Evidence: `doc.go:270-271`, `reedcli/watchdog.go:188-193`, `serverlock.go:54-57`.

**Tool calls**
- grep for wording about Down's listing rule across `internal`, `docs`, `pattern` and `PATTERN.md`, plus `reedcli/up.go:130-160` and `doc.go:190-205` and `262-280`: the manifest did not hold the `EndedServer` caller's body or those doc passages.
- `proctree_windows.go` note and `lifecycleplan_test.go:160-185`: needed the Windows no-server claim, and to check whether the removed test's touch assertion survives.

I created no throwaway repositories.

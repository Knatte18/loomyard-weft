```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each new or changed function and branch with concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- **`areaengine.Proc.Area` / `Self`.**
  - Not correct when the cgroup file has no `0::` line, such as a cgroup v1-only host. `Self` fails even with `Seccomp_filters: 0`, because the cgroup is read before the filter count is checked (finding 1).
  - Correct when the status has no `Seccomp_filters` line: it reads as 0 and returns not inside.
  - Correct for a deleted scope: the suffix is trimmed and the key parsed.
- **`InsideOtherArea`.**
  - Own-area pane: correct, returns false.
  - Another area's scope with ` (deleted)`: correct, returns true.
  - Host session scope: correct, returns false.
  - Missing pid: correct, returns an error, which the daemon turns into a refusal.
- **`ScopeHoldsProcess`.**
  - `self`/`sys` entries: correct, skipped.
  - A v1-only cgroup file: correct, skipped.
  - A process reaped between `ReadDir` and the read: not correct. The cgroup read fails with `ESRCH` rather than `ENOENT`, so the whole scan fails (finding 2).
- **`ParseScope` / `IsScopeOf` / `kindAndPID` / `isDecimal`.**
  - `lym-area-.scope`: correct, false.
  - `…-pane-.scope`: correct, false.
  - `…-x-pane-42.scope` against the key: correct, false.
  - `lym-area--pane-42.scope`: `ParseScope` answers key `-pane-42`. Harmless, since the refusal uses `IsScopeOf`.
- **`readPeer`.**
  - `ENOPROTOOPT` on `SO_PEERPIDFD`: correct, pidfd set to -1 and the poll skipped.
  - `SO_PEERCRED` fails after `SO_PEERPIDFD` succeeded: not correct, the pidfd is never closed (finding 3).
- **`peerProcess.gone`.**
  - pidfd -1: correct, false.
  - Zombie: correct, `POLLIN`, so gone.
  - Reaped: correct, `POLLHUP`, so gone.
  - `EINTR`: correct, retried.
- **`daemon.resolve` / `refuseOtherArea`.**
  - Reaped peer: correct, the `OtherArea` error refuses it.
  - Zombie in a removed scope of another area: correct, refused as inside another area.
  - Reused pid now a host process: correct, `OtherArea` passes and the pidfd poll refuses.
  - pid 0 off Linux: correct, not refused.
  - `deliver` and `confirm` bypass `resolve` in `serve`: correct.
- **`takeDaemonLock`.**
  - Lock free: correct, acquired.
  - Held, and a daemon answers on the socket: correct, `ErrDaemonRunning` at once.
  - Held by an old-placement daemon that exits within the wait: correct, acquired.
  - Held by a new daemon that has not yet listened: correct, `ErrDaemonRunning` after the wait.
  - wait 0: correct, `ErrDaemonRunning` at once.
- **`socketAnswers` / `removeUnansweredSocket`.** Absent path: correct, false. Behaviour is unchanged.
- **`hubgeom.MakeCreelSocketDir` / `lymtemp.MkdirPrivate`.**
  - Fresh directory: correct, created 0700.
  - Existing 0755 directory: correct, refused.
  - Link: correct, refused.
  - Concurrent create (`EEXIST`): correct, then checked.
  - Inside an area, with the creel root existing read-only: correct, `EEXIST` and then the check.
- **`CreelSocketPath` / `CreelGeometryAt`.** Path is `creel/<sn>-<h>/creel.sock`: correct.
- **`hubDirectory.Record`.**
  - Inside: correct, writes nothing.
  - No origin: correct, empty repository.
  - `registryErr`: correct, refused.
- **`hubDirectory.recorded` / `Geometry`.**
  - Area entry outside an area: correct, taken from the record.
  - Area entry with an empty `SocketPath`: correct, error.
  - Inside an area, unlisted hub: correct, error.
  - Plain hub outside: correct, derived.
  - Inside with `registryErr`: falls through to deriving from the Bolt record. This is unreachable, because `hubGeometry` fails earlier on the same seam.
- **`Startable`.**
  - Inside, own hub: correct, true. Inside, another hub: correct, false.
  - Outside, area hub: correct, false. Outside, `Find` error: correct, false. Outside, `registryErr`: true.
- **`RepositoryName`.**
  - Area entry with an empty repository: correct, error, so the mail is untrusted.
  - Plain hub: correct, read from origin.
- **`hubGeometry`.**
  - Outside: correct, derived.
  - Inside, own hub with an area entry: correct.
  - Inside with no entry: correct, refused with a way forward.
  - Not correct when `Self` errors, as above (finding 1).
- **`hubregistry.Open` / `areaOff`.**
  - Area file present: correct, on.
  - File absent and no scope holding a process: correct, off.
  - `Stat` gives `EACCES`: correct, error.
  - `UserConfigDir` fails: error, and every reader fails with it (finding 2).
- **`Records.Record`.** Upserts and clears `Area`, then drops gone entries: correct.
- **`Records.RecordArea`.**
  - An off entry: correct, dropped.
  - An `AreaOff` error: the entry is kept and written, then the error is returned (finding 4).
- **`AreaHubs`.** Any one entry's `AreaOff` error fails the whole read (finding 2).
- **`Find` / `Lookup` / `Live`.**
  - The area entry wins over the machine entry: correct.
  - Inside, an entry without a Bolt record: correct, counted.
  - A legacy entry the new record lacks, outside an area: correct, merged.
  - Legacy record ignored inside an area: correct.
- **`machineEntries` legacy read.** Corrupt legacy file: refused, naming the legacy path. Correct, but it blocks every read outside an area until the file is removed.
- **Outbound `attempt` with `Startable` false.** spawn is nil, the dial fails, `connLost` gives `codeConnectFailed`, and the call retries: correct.
- **`hubsverb` loop.** A `Geometry` error is swallowed to `daemon_answers: false`, where it was returned before. Acceptable.

**Findings**

1. **MEDIUM · design** · `internal/areaengine/inside.go:44-58` (`Area`, reached through `Self` at :78), consumed by `internal/creelcli/hubdirectory.go` `hubGeometry` (`areaengine.HostProc().Self()`) and `internal/hubregistry/hubregistry.go` `Open`
   - Summary: `Area` reads the cgroup file before it checks `Seccomp_filters`. So a host process whose `/proc/self/cgroup` has no `0::` line (cgroup v1-only host), or whose cgroup cannot be read, gets an error from `Self` even with no seccomp filter.
   - Effect: `hubGeometry` and `hubregistry.Open` then fail. Every creel client and daemon fails, and so do `lym creel hubs`, `lym machine start`, slack's `liveHubGeometries` and reed retile, where the process is in no area at all.
   - Fix direction: test `filters < 1` before reading the cgroup.
   - Evidence: `inside.go` `Area` (status read, then `p.scope(pid)` returning `errNoUnifiedCgroup`, then the `filters < 1` check); `hubGeometry`'s `Self()` error return; `Open`'s `Self()` error return.

2. **MEDIUM · design** · `internal/areaengine/inside.go:96-104` (`ScopeHoldsProcess`), and `internal/hubregistry/hubregistry.go` `AreaHubs` (`off, err := r.AreaOff(...); if err != nil { return nil, err }`)
   - Summary: the scan skips only `fs.ErrNotExist` and `errNoUnifiedCgroup`. A process reaped between `os.ReadDir` and its cgroup read gives `ESRCH`, the kernel's answer from `proc_single_show` once the task is gone, so the scan returns an error. The doc says such a process "is skipped".
   - Effect: `AreaHubs` turns any one entry's `AreaOff` error into a failure of `Live`, `Find` and `Lookup` for every caller, for as long as an area entry's file is gone. Each such read rescans all of `/proc`, so cross-hub lookups, `lym creel hubs`, machine start and slack fail at random.
   - Evidence: `inside.go` `ScopeHoldsProcess` error filter; `hubregistry.go` `AreaHubs` loop.

3. **LOW · design** · `internal/creelengine/peer_linux.go:30-41` (`readPeer`)
   - Summary: both getsockopts run in one `Control` callback. When `credErr != nil` the function returns without closing a pidfd that `SO_PEERPIDFD` already handed out, so the daemon leaks one descriptor per such connection.
   - Evidence: `readPeer`, `if credErr != nil { return peerProcess{}, ... }` placed before the pidfd handling.

4. **LOW · design** · `internal/hubregistry/hubregistry.go` `RecordArea` (`offErr` returned after `state.UpdateJSON` succeeded)
   - Summary: when another entry's `AreaOff` check fails, `RecordArea` has already written the caller's entry but returns that unrelated error. Its caller, `lym area start`, cannot tell a failed upsert from a successful one with a stale-entry check error, and would refuse to boot over a registry it did update.
   - Evidence: `RecordArea` body, `return offErr` after a nil `err` from `UpdateJSON`.

**Tool calls**
- Read `server.go` `Run` body, `identity.go` `paneOfPeer` and `client.go` `connect`. My context lacked `Run`'s start order (lock, then `recordHub`, then listen) and the ancestry walk, both needed to trace `takeDaemonLock` and the `resolve` paths.

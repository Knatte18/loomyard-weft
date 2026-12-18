```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff, taking each changed function or branch with one concrete case.

**Cases run**

| Function / branch | Case | Result |
|---|---|---|
| `UserUnits.KeepLinger` | user with no session and not lingering | **wrong** (F1) |
| `UserUnits.Keep` / `State` / `parseUnitState` | no bus on `daemon-reload`, not-found unit, missing key | ok |
| `unitText`, `PeerServiceUnit`, `OwnUserServerUnit` | non-default state directory | gap (F4) |
| `UnitStarts.OwnUserServer` / `ownUserServes` | active, not loaded, absent pid file, stale pid file | stale pid wrong (F3) |
| `UnitStarts.PeerService` | not booted, no bus, held lock | ok |
| `startOwnUserServer`, `startPeerService`, `probeOwnUser` | child exits `RunningExit`, probe writes nothing | ok |
| `peercli` `runStart` / `keepAndStart` | tent, WSL with no name, serve off, probe refusal | ok apart from F1 |
| `runOffer` / `offerDestination` / `tailnetAddress` / `recordedPort` | no port recorded, no tailscale, `--ssh` with no port | ok |
| `setupNote`, `lackingRootSteps`, `runList`, `runServe`, `runKeepOff` | unreadable setup record, empty list | ok |
| `machinecli` `startOwnUserServer` / `startPeerService` / `unitStartsOf` | unreadable record, not recorded, outside unit | ok |
| `Start`, `LackingRootSteps`, `staleSetupReason`, `lackingPackagesReason` | exception, rerun, bad port, no dpkg | ok |
| `Approve` key change and narrowing, `Revoke`, `withRevokedPorts`, `parkFreed`, `dropFreedParks`, `pinHubs` | unknown boot, entry with no boot, empty hubs | ok |
| `SyncPolicy`, `policyOf`, `KeyLines` | missing directory, unchanged file, keyless peer, no hubs | ok |
| `holdForward` | stdin EOF, unreadable policy, peer dropped | ok |
| `RunPeerService` / `runPeerServiceMode` | lock held, closed watcher, failed sync | ok |
| `runKeysMode` | non-farm user, missing policy, run as root | ok |
| `renderSetupScript`, `keysWrapperScript`, `sshdDropInText` | first run with no policy, quote in path | ok |
| `farmLogonCommand` | Tailscale not up yet at logon | **wrong** (F2) |
| `windowsSetupScript` batch | run from the UNC path across `wsl --shutdown` | risk, unverified (F5) |
| `gatecli` `runFarmPair`, `farmLackingWarning`, `updateFarmMachine` | lacking package, earlier build's notice | ok |

**Findings**

**F1. MEDIUM, design. `lymnet/farmserve/units.go:173-175`, reached from `internal/peercli/start.go:191`.**
`KeepLinger` treats any `loginctl show-user` failure as fatal. For a user with no logind session who is not lingering, `loginctl` exits 1, which is the state lingering is meant to fix.
- On this machine, `loginctl show-user nobody --property=Linger` printed `Failed to get user: User ID 65534 is not logged in or lingering` and exited 1.
- `keepAndStart` then returns the error before writing any unit or starting any process, so `enable-linger` is never attempted and every rerun from such a context fails the same way.
- Whether the Windows script's final `wsl.exe -e … lym peer start` has a logind session is unverified.
- `farmkit` has no recording of this answer; it only replays `Linger=yes` and `Linger=no`.

**F2. MEDIUM, design. `lymnet/peerengine/windowssetup.go:65` (`farmLogonCommand`, discovery step).**
`tailscale ip -4 2>$null` runs under `$ErrorActionPreference='Stop'` in `powershell.exe`, which is Windows PowerShell 5.1.
- In 5.1, redirecting a native command's stderr under `Stop` turns any stderr line into a terminating `NativeCommandError`.
- When Tailscale is not up yet at logon, it writes to stderr. The first read then throws out of the `while` loop into `Invoke-Step`'s catch.
- The ten-minute retry D10 asks for never happens, and the discovery port stays unproxied until the next logon.
- This rests on documented 5.1 behaviour and was not run here. The test only checks that the string `tailscale ip -4` is present.

**F3. LOW, design. `lymnet/farmserve/unitstarts.go:240-260` and `:83-85`.**
`ownUserServes` trusts any live process whose pid is in the pid file.
- The server removes the file only on a clean exit (`serve.go:289-293`), so a SIGKILL or power loss leaves it behind.
- If the pid has been reused and the unit is loaded but inactive, the start reports the server running outside its unit, starts nothing, and tells the operator to `kill <pid>`, which is an unrelated process.
- Card 8 prescribes reading the pid without the lock, but not trusting a reused pid. Comparing the process's executable or start time would close it.

**F4. LOW, design. `lymnet/farmserve/units.go:397-401` (`unitText`).**
The units carry no `Environment=`, and the user manager does not inherit shell exports.
- With `LYM_STATE_HOME` or `XDG_STATE_HOME` set only in the operator's shell, the unit's peer service reads the default state directory, finds an empty record, and `SyncPolicy` overwrites `/var/lib/lymfarm-policy` with no peers. That locks every peer out.
- `ExecStart=<lym> …` is also unquoted, so a path containing a space or `%` breaks the unit.

**F5. LOW, design, unverified. `lymnet/peerengine/windowssetup.go:89` and `:95`.**
The batch file is run from `\\wsl.localhost\<distro>\…`, and steps 1 and 2 run `wsl --shutdown`. `cmd.exe` rereads a batch file line by line, so it may lose the file while the distribution is down and abort before creating the farm user. The old script was copied to Windows first. Nothing I could run shows whether accessing the share restarts the distribution in time.

**Tool calls**
1. `grep` for the pid file and own-user flag, plus `loginctl show-user nobody`: the pid writer and real `loginctl` behaviour were not in context.
2. Read `serve.go`, the `modes.go` dispatch, `ReadPolicy`/`Accepts` and `sshdest.Parse`: these are unchanged callees the changed code relies on.
3. `grep` for the pid file's write and removal: needed to judge the stale pid case.

No throwaway repository was created.

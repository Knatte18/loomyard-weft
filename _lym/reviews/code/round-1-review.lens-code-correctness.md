```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff `e23122cbe..HEAD`, read-only.

**Case list**

| Function or branch | Case run | Result |
|---|---|---|
| `decideServerStep` / `lacksOffered` | settling; role dropped with 0 and 1 runs; offered 0; offered refused; `waited` exactly at the bound; failed with no newer release | correct |
| `serverKeeper.keep` | step fails twice, a record event arrives, then success; ctx ended | correct |
| `serverKeeper.act` | `Mode == ""`; record read fails; step is leave | correct |
| `gather` | no status file; status that does not decode; a server that serves while a failed record exists | **finding 2**, the last case |
| `replace` | hold times out; `putIn` refused with failed 0 and failed 5; `errNoLogin` | correct |
| `start` | unproven release: success, `errNoLogin`, ctx end, quick failure | correct |
| `start` | unproven release: the entry's 2 min bound passes | **finding 2** |
| Keeper restarted between `putIn` and `start` | the same serial is put in again; the login script compares no serial, so it installs | correct |
| `ready`, `Start`, `Stop` | no setup record; revision 4; unit not loaded | correct |
| `ServerSteps.putIn`, `login` | login refuses early; exit 255; exit 1 with empty output; `ErrWaitDelay` | correct |
| `offered` | no share; no trusted key; bad signature | correct |
| `startEntryServer` | exit 3; early exit with and without output | correct |
| `startEntryServer` | slow start past the bound | **finding 2** |
| `stopEntryServer`, `terminate` | no lock file; empty pid; process already gone | correct |
| `HoldRuns`, `awaitHeld`, `holdGrants` | no server; server lost mid-hold; ctx end; caller leaves early | correct |
| `ReadFailedRelease`, `RecordFailedRelease`, `LiftFailedRelease` | no file; lift with nothing recorded | correct |
| `FarmLoginCommand`, `LoginScript` install | loopback address; no trusted key; wrong hash | correct |
| `checkBuild` | file missing; unchanged; other build; signal repeated after `Run` restarts | correct |
| `Discovery.Run` drain branch | ctx ends mid-drain; `resume` called after the connections end | correct |
| `drain` / `waitOutSentRuns` | one hub, one finite run | correct |
| `waitOutSentRuns` | a hub that keeps getting runs | **finding 1** |
| `waitOutSentRuns` | `hub.Runs()` fails while a run is active | **finding 3** |
| `waitOutSentRuns` | a run starts between the 0 read and the end of the connection | correct: the farm starts nothing before the tree ends, so the listener refuses the lease |
| `runStart` lift, `addFarmReleases` | nothing recorded; undecodable record | correct |

**Findings**

1. **BLOCKING, design: `lymnet/peerservice/drain.go:103`.** While a peer service drains for a restart, its hubs still send new runs, so the wait may never end.
   - Case: a hub has run A active when another `lym` is installed. `runs > 0` hits `continue`, so that hub's farm connection stays open and nothing tells its listener.
   - A second gate call then passes `admit`, leases over the open connection and calls `startRelaying`, which raises `ActiveRuns`. With overlapping runs the two-second poll never reads 0, and the service stays on the old build.
   - The decision record, line 60, says: "It first takes no new run and waits until no run it relays is active." `HoldFarmRuns` covers only this machine's own farm server.
   - Evidence: `drain.go:95-118`; `lymnet/farmlisten/socket.go`, the `admit`, `lease` and `startRelaying` calls; `lymnet/farmlisten/drain.go`, `admit` refuses only on the listener's own drain.
   - The restart test in `discovery_test.go` uses one fixed run count and never offers a new run during the drain.
   - Traced by reading, not run.

2. **MEDIUM, design: `lymnet/farmserve/serverkeeper.go:261` (`start`), with `lymnet/farmserve/entry.go:100-103`.** A slow start is recorded as a failed release while its server lives on, and the record then outlasts a working farm.
   - Case: release 5 is put in and its server takes connections after 2 min 10 s. The entry returns "has not taken connections within", without ending the detached server. `start` records `FailedRelease{5}` and clears `putIn` and `unproven`.
   - The server then serves. `gather` reports it serving, the step is leave, and nothing lifts the record, since only an unproven success or `lym peer start` does. `lym peer list` says the farm "stays down" while it serves.
   - After a reboot the server is not serving, `lacksOffered` is false (5 is not above 5) and `failed != 0`, so the keeper never starts it. The same holds after the server takes release 6 from the share itself.
   - Evidence: `serverkeeper.go`, `decideServerStep` (`case facts.failed != 0`) and `start`; `internal/peercli/list.go:185`.
   - Fix direction: end the server when the bound passes, or lift the record once a server serves.

3. **LOW, design: `lymnet/peerservice/drain.go:99-109`.** A failed read of a hub's run count counts as no run, so the drain ends that hub's farm connections under a live run.
   - Case: `RelayedRuns` returns `0, err` from a failed lock probe or an unreadable state record while a run is active. The code warns, falls through `runs > 0` and calls `endFarmsWhere`, which cuts the run. One failed read is enough, although the loop polls again every two seconds.
   - Evidence: `drain.go:99-109`; `lymnet/farmlisten/state.go:285-292`.

**Tool calls (5)**
- `failedrelease.go`, `farmlogin.go`, `farmHubs`, `RunEntry`: exact failure returns; the context held only a summary.
- `unitstarts.go`, `scheduler.pause`, `readPeerRuns`, `answers`: callees of the keeper and the hold; the context held only a summary.
- `farmlisten/socket.go`, plus line numbers: how a listener admits runs and handles a lost farm, one hop past the drain.
- Serial checks in `farmserve`, and the first part of `LoginScript`: whether the same release can be put in twice.
- The rest of `LoginScript`: the previous call's output was cut before the install lines.

No throwaway repository was created.

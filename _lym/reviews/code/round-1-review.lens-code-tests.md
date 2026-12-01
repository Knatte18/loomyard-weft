```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Coverage list: each behaviour and the test that pins it**

- **Scope-name builder** (`SupervisorScope`, `Scope`): `TestScopeNames`.
- **`IsScopeOf`, whole-name match** (key prefix, kind, decimal pid): `TestIsScopeOf`, every row.
- **`ParseScope`:** `TestParseScope`. No row covers a name that reads both as a supervisor scope and as a kind scope of a shorter key, even though the doc comment states that rule.
- **`HubKey`:** `TestHubKey`, which is tautological (F5).
- **`AreaFilePath`:** `TestAreaFilePath`. `AreaFile` has no row; it is a thin wrapper.
- **`Proc.Area`** (seccomp count 0, 1 or 2, missing count, non-area scope, deleted scope, missing process): `TestProcArea`.
- **`Proc.InsideOtherArea`:** `TestProcInsideOtherArea`. Removing the ` (deleted)` trim breaks no row (F1).
- **`Proc.Self`:** `TestHostProcMatchesRecordedFormats/SelfReadsWithoutError`.
- **`Proc.ScopeHoldsProcess`:** `TestProcScopeHoldsProcess`.
- **`readPeer` and `gone`**, peer exited reaped or unreaped: `TestDaemon_PeerGone` (tier1). The `ENOPROTOOPT` branch and the poll-error refusal have no row.
- **`refuseOtherArea`**, other area or unreadable: the `TestDaemon_Protocol` rows `APeerInsideTheAreaOfAnotherHub…` and `APeerWhoseProcessCannotBeRead…`.
- **Deliver and confirm bypass the refusal:** `APeerInsideTheAreaOfAnotherHubStillGetsItsOwnAnswer…`.
- **`takeDaemonLock` and `PlacementLockWait`:** the three new `TestDaemon_Lifecycle` rows.
- **Outbound worker honours `Startable`:** the `TestScheduler_Outbound` row `AReceivingHubThisDaemonMayNotStart…`.
- **`SocketDirName`, `CreelSocketPath`, `CreelGeometry`, new path:** `TestCreelGeometry`.
- **`CreelGeometryAt`:** reached through `TestHubDirectory`'s area-hub row.
- **`MakeCreelSocketDir`:** used only as setup. No row asserts the creel root's 0700 mode or a refusal through it (F7).
- **`lymtemp.MkdirPrivate`:** `TestMkdirPrivate`.
- **Machine record in the hub directory, with socket path and repository:** `TestRecord/StoresSocketPathAndRepository` and `/RecordLivesInTheHubDirectory`.
- **Area registry:** `TestRecordAreaAndAreaHubs` covers upsert, drop on write, reader leaving an entry out, check error and corrupt file.
- **Area entry wins in Find, Live and Lookup:** `TestAreaHubsInLiveLookupAndFind`.
- **Older binary's record:** fills in outside an area, ignored inside, both in `TestLookup`. A corrupt legacy record has no row (F8).
- **Inside reading with no Bolt check:** `TestLookup/InsideCountsAnEntryWithNoBoltShortname`.
- **`Open` and `areaOff`**, the production drop predicate and `Inside` detection: no row (F2).
- **`hubDirectory.Record`:** covered for socket path with an empty repository, and for no write inside an area. No row covers a non-empty repository (F3).
- **`hubDirectory.Geometry` and `RepositoryName`:**
  - Area hub's values from its registry entry: covered.
  - An entry with no repository is refused: covered.
  - Inside an area, an unlisted hub or an entry with no socket is refused: covered.
  - Inside an area, success from a machine-record entry: no row (F4).
- **`hubDirectory.Startable`:** four rows. The `registryErr` and `Find`-error branches have no row (F6).
- **`hubGeometry`:** the outside branch runs through every CLI rig. The inside branch has no row, and `Self` is not injectable.
- **`hubs` verb listing area hubs** with their recorded repository: no row (F9).
- **`serveDaemon` wiring** of `OtherArea` with the hub key: no row.
- **Callers moved to `Records`** (machinecli, slackcli, reedcli): their existing tests were updated and still assert.

**Findings**

- **F1 — MEDIUM, design.** `internal/areaengine/inside.go:71`, in `InsideOtherArea`. Deleting the ` (deleted)` trim fails no test.
  - The one deleted-scope row, `InsideOwnAreaWithDeletedScope` at `internal/areaengine/inside_test.go:~102`, expects false, and `ParseScope` already rejects the untrimmed name, so the result is false either way.
  - No row has a deleted scope of another hub's area expecting true. That is the exited, unreaped sender case D8 names.
  - Fix: add a row with `Seccomp_filters: 1`, a cgroup ending `lym-area-lym-hub-ffffffff-pane-42.scope (deleted)` and want true.
- **F2 — MEDIUM, design.** `internal/hubregistry/hubregistry.go`, `Open` and `areaOff`. The production rule for dropping a registry entry has no test.
  - The rule: the area file is gone and no scope holds a process.
  - Every hubregistry and creelcli test stubs `AreaOff`, so breaking `areaOff` passes, whether it ignores the area file or inverts `held`.
  - `Records.Inside` as `Open` sets it is not pinned either.
  - Evidence: the area_test.go header says "The area check is a stub"; `hostRecords` and `areaRecords` in the tests.
  - Fix: make the config directory and proc root injectable in a constructor `Open` calls. Then add tier0 rows for: area file present; file absent with a scope holding a process; file absent with none.
- **F3 — MEDIUM, design.** `internal/creelcli/hubdirectory.go:72`, in `hubDirectory.Record`. Writing the hub's repository name into its machine-record entry is not pinned.
  - The only row, `Record writes … an empty repository for a hub with no origin`, passes even if `Record` always writes `""`.
  - Inside an area, trust reads `entry.Repository`, so that regression would silently make every hub untrusted there.
  - Fix: add a row over a hub with a GitHub origin remote that asserts `entry.Repository == "Owner/Repo"`.
- **F4 — MEDIUM, design.** `internal/creelcli/hubdirectory.go`, `recorded`, `Geometry` and `RepositoryName` with `Inside` set. No row covers a successful inside-area resolution of a hub without an area from its machine-record entry.
  - That is D8's "a hub without an area from its machine-record entry".
  - The inside rows at `hubdirectory_test.go:~203` cover only the refusals, so a `recorded` that refuses every machine entry inside an area would pass.
  - Fix: record a machine entry with a socket path and repository, then assert that `Geometry` and `RepositoryName` through `recordsInside` return them.
- **F5 — LOW, consistency.** `internal/areaengine/area_test.go:~131`. `TestHubKey` is tautological.
  - Its expected value is `reedengine.ServerName(tt.path)`, the very call `HubKey` makes.
  - Fix: assert a literal key for a fixed path, e.g. `lym-hub-<8 hex>` worked out once from the path's SHA-256.
- **F6 — LOW, design.** `internal/creelcli/hubdirectory.go`, `Startable`. The branch where the records cannot be opened (answers true) and the `Find`-error branch (answers false) have no rows.
- **F7 — LOW, design.** `internal/hubgeom/creelgeom.go`, `MakeCreelSocketDir`. No test asserts that the creel root and the hub directory come out 0700, or that a non-private creel root is refused through this function or through the daemon start. Callers use it only as setup.
- **F8 — LOW, design.** `internal/hubregistry/hubregistry.go`, `machineEntries`. No row covers a corrupt older-binary record outside an area, which should be refused naming the legacy path.
- **F9 — LOW, design.** `internal/creelcli/hubsverb.go`. No `hubs` verb row lists an area hub with its registry repository and socket.

Outside my lens, one note for the handler: `TestHelperConnect` (`internal/creelengine/peer_linux_test.go`) is a child-process body written as a test function. `PATTERN-test-speed` says such a body runs from `TestMain`. The non-Linux `t.Skip` rows in `inside_test.go` and `server_test.go` also skip by design.

Tool calls:
1. A grep of test files for the `MakeCreelSocketDir`, `CreelGeometryAt` and `CreelSocketPath` tests, `hubregistry.Open` and `hubGeometry` calls, and the `hubs` verb's assertions. My context had the diff but not which test files outside it exercise these helpers.

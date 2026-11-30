---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-tests
    location: internal/reedcli/retile_test.go:51
    summary: AnUnreadableRecordListsNone hand-writes the bytes { into hubregistry's record file, a stand-in PATTERN-test-stand-ins forbids for another module's record
    fix: "In TestOtherHubBoltDirsIn/AnUnreadableRecordListsNone, stop writing content into hubregistry's record. Record one hub through hubregistry.Record, as recordHub does (root and registry from t.TempDir()), then make the record unreadable with permkit.Chmod(t, filepath.Join(registry, hubregistry.RecordFileName), 0o000) from internal/testkit/permkit, which the pattern allows since it writes no content. The row's name AnUnreadableRecordListsNone stays accurate. The unreadable file makes hubregistry.Live return its read error, so otherHubBoltDirsIn still answers nil. Unverified: that the test still fails once otherHubBoltDirsIn stops returning nil on a Live error, and how permkit.Chmod behaves for a root user; read internal/testkit/permkit/permkit.go to confirm. Drop the os.WriteFile import if nothing else uses it."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/reedcli/placewindowchild_integration_test.go:249
    summary: No test pins that placementRequest and retileFlow pass the other hubs' Bolt checkouts, so dropping the wiring that turns the fix on in production leaves every test green
    fix: "In the tier 1 placementRequest test (placewindowchild_integration_test.go, the table around line 230), record a second live hub into the machine record the test process reads: build a hub directory with fabricengine.WriteShortname under its fabriclayout.BoltDir and call hubregistry.Record with the directory standalonestate.UserStateDir() answers, then assert got.OtherBoltDirs equals []string{fabriclayout.BoltDir(thatHub)}. Unverified: whether other reedcli tests read that same machine record and would be disturbed by the extra entry; tmuxkit.Main points XDG_STATE_HOME at one temporary directory for the whole package, so if they do, give otherHubBoltDirs' caller the registry directory as a parameter instead. retileFlow needs a KDE session check to pass before it builds the request, and no seam for it was found; leave retileFlow unpinned unless such a seam exists."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/flow_test.go:371
    summary: No test pins that the other hubs' places are read under the placement lock at each locked query rather than once per request
    fix: "Add a row to TestFlow_Place beside AnotherHubsWindowKeepsItsZone: put planWindow(60, \"d2\") on d2 and call h.seedOtherHub() with no entries before h.place(), then in h.onQuery write homed(60, \"d2\", 0) into that other hub's places file through writePlaces(PlacesPath(boltDir), ...) once the query count reaches the locked query. Assert the same apply as AnotherHubsWindowKeepsItsZone. seedOtherHub must hand back the boltDir it created for this; change it to return that path."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/kwinplace/watch.go:54
    summary: Regrid's opening doc sentence still says the grid is built around the hub's windows and takes as many zones as they are, while the grid now also takes a zone for each window another hub remembers
    fix: "Rewrite watch.go:54-55 to: \"Regrid builds again, under the placement lock, the grid of desktop around the windows of the hub that sit on it and the other windows there that any hub of the machine remembers,\" then \"so the grid takes as many zones as they are and no more than the screen takes.\" On line 60, make the untouched case explicit: \"A desktop that no longer exists, that holds no window of the hub to grid, or whose grid already stands so is left untouched.\""
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/kwinplace/flow.go:42
    summary: The OtherBoltDirs field docs say other hubs' windows keep their zones, but a placement may shift them to another zone index behind the placing hub's homed windows
    fix: "In internal/kwinplace/flow.go:42 and internal/kwinplace/retile.go:33, change \"and keep their zones\" to \"and keep a zone in the grid built there\"."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:34
    summary: The change description's Tests section says each of the three flow tests pins that another hub's window takes room from a full home, but only the Retile row pins a full home
    fix: "Replace summary.md line 34 with: \"Each pins that the other hub's window gets a zone in the applied grid after the hub's own windows; the Retile row also pins that such windows take room from a full home, so a window of the hub homed there is left out as full.\""
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/reedcli/retile.go:46
    summary: No test covers otherHubBoltDirs falling back to no other hubs when the per-user state directory cannot be found
    fix: "Add a non-parallel test in internal/reedcli/retile_test.go, its comment naming the environment it changes: t.Setenv(\"HOME\", \"\") and t.Setenv(\"XDG_STATE_HOME\", \"\"), then assert otherHubBoltDirs(t.TempDir()) is nil. Unverified: that standalonestate.UserStateDir errors on an empty HOME with XDG_STATE_HOME unset on Linux; read stateRootFor in internal/standalonestate/standalonestate.go first, and drop the row if no environment makes it fail."
---

### [BLOCKING] The unreadable-record row hand-writes hubregistry's record

**Location:** `internal/reedcli/retile_test.go:51`
**Issue:** The row writes `{` into `hubs.json` with `os.WriteFile`.
`PATTERN-test-stand-ins` says a record of another module is written only by that module's own writer, that the test edits no byte of it, and that malformed-content refusal is tested where the parser lives.
It allows making the file unreadable instead, which provokes the same error path in `otherHubBoltDirsIn` without writing content.

### [MEDIUM] The wiring of other hubs into the reed verbs is untested

**Location:** `internal/reedcli/placewindowchild_integration_test.go:249`
**Issue:** `placementRequest` sets `OtherBoltDirs` at `placewindowchild.go:195` and `retileFlow` at `retile.go:102`.
No reedcli test asserts either field.
These two lines are what turn the fix on for `place-window`, `watch-window` and `retile`, and deleting them keeps the gate green.

### [LOW] The read under the lock at each locked query is unpinned

**Location:** `internal/kwinplace/flow_test.go:371`
**Issue:** `placeLocked` reads `readOtherPlaces(req.OtherBoltDirs)` after the lock is taken (`flow.go:332`), and the change description names that as a design decision.
No row writes another hub's entry between the first query and the locked one, so moving the read outside the lock would pass every test.

### [LOW] Regrid's opening doc sentence undercounts the grid

**Location:** `internal/kwinplace/watch.go:54`
**Issue:** The sentence the diff left unchanged says the grid is built around the hub's windows and takes "as many zones as they are".
The lines the diff added say another hub's window keeps a zone too, and `gridOrder` gives it one through `otherWindows`.
The untouched case at line 60, "holds no window to grid", also reads as if other hubs' windows would be gridded, while `Regrid` returns at `watch.go:92` when no window of the hub itself is left.

### [LOW] "keep their zones" claims more than placement does

**Location:** `internal/kwinplace/flow.go:42`
**Issue:** `targetOrder` gives another hub's windows no order key, so they sort after the placing hub's homed windows and can change zone index.
They stay tiled, which is the fix; the field docs at `flow.go:42` and `retile.go:33` promise their zones are kept.

### [LOW] The change description overstates what each flow test pins

**Location:** `_lym/landing/summary.md:34`
**Issue:** The sentence attributes both claims to all three tests.
`AnotherHubsWindowKeepsItsZone` and `AnotherHubsWindowKeepsItsZoneAfterTheOthers` pin a zone only; neither has a full home.
Only `AnotherHubsWindowsKeepTheirZonesAndTakeRoom` reports a window `reasonFull`.

### [NIT] The state-directory fallback is untested

**Location:** `internal/reedcli/retile.go:46`
**Issue:** `otherHubBoltDirs` logs and returns nil when `standalonestate.UserStateDir` fails, and no test reaches that branch.

## Rejected

- code-affected-set's NIT on the names `hubWindowIDs` and `hubWindowsOn`: the answer key names these two functions as the ones to widen in place, and their doc comments now state the widened set.

## Focus notes

- Regrid on a desktop where only another hub's windows remain (`watch.go:92`): no apply runs, so nothing is untiled, and the old grid keeps an empty zone where the closed window was. Before the diff the same desktop got the same outcome. The Seen defect is untiling, which this case does not show, and the Idea names only `hubWindowsOn` and `hubWindowIDs`, so this is not a defect against the answer key. The change description states the case accurately.
- Every other path that decides whether a window belongs to the hub (`reportUpdateFrom`, `recordRetiled`, `planRetile`'s members, `putBack`'s `stranded` and `givenBack`) still reads the hub's own places alone. No path moves, records, rehomes or renumbers another hub's window. Room in `planRetile` and in `Plan` counts other hubs' windows.
- `readOtherPlaces` takes a shared lock on the other hub's `places.lock`. That creates the lock file in the other hub's untracked `.lym/window-places` when the directory exists, and reads without a lock when it does not. An absent or undecodable file reads as empty. Every write that can hold that lock for longer, `RecordReport` and `recordRetiled`, runs under the same placement lock, so it cannot stall a placement that holds it.
- The placement lock sits in `standalonestate.UserStateDir`, one per user on the machine, so it serializes placements across hubs. `flow.go:21` and the change description say so, and that is accurate.
- `otherHubBoltDirsIn` compares cleaned paths. An own hub recorded under another spelling would come back as another hub. Its entries are then counted twice, which changes no result, because the placed window is excluded by its internal id first. A stale or duplicate record entry adds only a repeated read.
- Merge danger: the diff changes no record format, no setting's meaning, deletes nothing and pushes nothing. `two-way` holds, and `kwinplace` names the placement behaviour the reed verbs feed.

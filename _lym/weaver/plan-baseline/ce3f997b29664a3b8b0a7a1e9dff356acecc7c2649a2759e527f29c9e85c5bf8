# Card 2 — the farm throttle record's reader moves into gateslot

**Create:**
- `plan:internal/gateslot#FarmThrottle` -> `type FarmThrottle struct`
- `plan:internal/gateslot#FarmThrottle.On` -> `func (t FarmThrottle) On(now time.Time) bool`
- `plan:internal/gateslot#FarmThrottlePath` -> `func FarmThrottlePath(dir string) string`
- `plan:internal/gateslot#ReadFarmThrottle` -> `func ReadFarmThrottle(dir string) (FarmThrottle, error)`
- `plan:internal/gatecli#FarmMachinesOfHub` -> `func FarmMachinesOfHub(stateDir, hubPath string) (map[string]string, error)`

**Delete:**
- `internal/gatecli#farmThrottle`
- `internal/gatecli#farmThrottle.on`
- `internal/gatecli#farmThrottlePath`
- `internal/gatecli#readFarmThrottle`

**Edit:**
- `internal/gatecli#throttleOf`
- `internal/gatecli#requestFarmLease`
- `internal/gatecli#farmThrottles`
- `internal/gatecli#setFarmThrottle`
- `internal/gatecli#TestHubThrottle_FollowsTheRecordOfTheHubsFarmMachine`

**Extends:**
- `internal/gateslot/doc.go`

**Uses:**
- `internal/gatecli/doc.go`
- `internal/gatecli#listPairedFarmMachines`
- `internal/gatecli#hubFarmMachines`

**Intent:**
The throttle record's reader moves from `internal/gatecli/farmthrottle.go` into `internal/gateslot`, so the hub view reads the throttle through its owner and gatecli keeps calling it (D8).

- `gateslot.FarmThrottle` is `gatecli`'s `farmThrottle` as it stands: one field `Until time.Time` with the JSON key `until`; `On(now)` is the old `on`.
  `FarmThrottlePath(dir)` joins `lymdirs.FarmThrottleRecordName` to a farm machine's directory, and `ReadFarmThrottle(dir)` reads it through `state.ReadJSON`, the zero value with no record.
  These live in a new file of `gateslot` beside the other farm reads; `gateslot` already imports `lymdirs` and `state`.
- gatecli's `throttleOf`, `requestFarmLease`'s `holds` closure and `farmThrottles` call `gateslot.ReadFarmThrottle` and `On`; `setFarmThrottle` writes a `gateslot.FarmThrottle` to `gateslot.FarmThrottlePath(machine.dir)`.
  The writer stays gatecli's, so the record keeps one writer.
- `FarmMachinesOfHub(stateDir, hubPath)` returns, by farm machine name as `lym gate farm throttle status` lists it, the directory of each farm machine whose record lists the hub, through `listPairedFarmMachines` and `hubFarmMachines`.
  It is the hub view's way to the rows of its farm panel (card 9 calls it from `internal/viewcli`); no farm machine paired gives an empty map.
- The search `grep -rn "farmThrottle{\|readFarmThrottle\|farmThrottlePath\|\.on(" internal/gatecli` found every caller listed above.
  `execution.farmThrottle` is a method of the same name and stays as it is.

Test: `TestHubThrottle_FollowsTheRecordOfTheHubsFarmMachine` (tier0) writes the unreadable record through `gateslot.FarmThrottlePath`, and gains one assertion right after that write, once `0broken-2222` is paired:
`FarmMachinesOfHub(stateDir, "/hubs/a")` returns `neve.local-2222` and `0broken-2222` with their directories, and `/hubs/c` returns an empty map.
It adds well under 0.1 seconds to one tier0 run.

**ImpactSummary:** One type and two functions move to gateslot; four gatecli callers and one test switch to them; one new gatecli export with no caller yet.

**Commit:** 2: gateslot: own the farm throttle record's reader

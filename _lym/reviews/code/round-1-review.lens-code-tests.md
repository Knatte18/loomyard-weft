```yaml
lens: code-tests
outcome: reported
```

**code-tests lens.** For each behaviour the diff adds or changes, I looked for the test that would fail if it broke. Four have none, and one new test breaks a repository rule.

**Per behaviour, the test that pins it:**
1. `Plan`/`hubWindowsOn` count a window another hub remembers, which takes a zone and room on the target desktop. Pinned by `TestFlow_Place/AnotherHubsWindowKeepsItsZone` (`internal/kwinplace/flow_test.go:371`). Without that window the grid falls to 1×1 `[w1]`, so the test fails.
2. `Plan` passes over a desktop that other hubs' windows fill. The test pins it indirectly: it is the same `len(windows)` that row 1 pins through the grid size (`planner.go:188-189`). There is no row of its own.
3. `Retile`/`hubWindowIDs`/`planRetile`: other hubs' windows keep their zones as they stand, take room from a full home, and are never moved. Pinned by `TestFlow_Retile/AnotherHubsWindowsKeepTheirZonesAndTakeRoom` (`retile_test.go:178`), which checks zones `w1,w60,w61`, `t2` reported full, and only `w1` moved.
4. `Regrid`: another hub's window keeps its zone after the members. Pinned by `TestFlow_Regrid/AnotherHubsWindowKeepsItsZoneAfterTheOthers` (`watch_test.go:152`), through `regrid`, which calls `h.retileRequest` (`watch_test.go:135-136`), which now carries `OtherBoltDirs`.
5. `putBack` gives other hubs' windows their zones. Covered indirectly: it receives the same `hub` map as row 3 (`retile.go:198`). Nothing pins it on its own, and it needs nothing more.
6. Other hubs' places are read inside each locked query, so an entry written during the waits counts (a design claim in `summary.md:26`). Pinned by **none**.
7. `readOtherPlaces` reads an absent or unreadable places file of another hub as empty. Covered by `ReadPlaces`' own tests, since `readOtherPlaces` only loops over it.
8. `otherHubBoltDirsIn` returns the other live hubs and leaves out its own hub. Pinned by `TestOtherHubBoltDirsIn/TheOtherLiveHubs` (`internal/reedcli/retile_test.go:37`).
9. `otherHubBoltDirsIn` lists none on an unreadable record. Pinned by `TestOtherHubBoltDirsIn/AnUnreadableRecordListsNone` (`retile_test.go:48`), but by a rule-breaking setup (finding F1).
10. `otherHubBoltDirs` lists none when `UserStateDir` fails. Pinned by **none**.
11. `placementRequest` passes `OtherBoltDirs` to `place-window`. Pinned by **none**.
12. `retileFlow` passes `OtherBoltDirs` to `retile` and `watch-window`. Pinned by **none**.

**Findings:**

- **F1 — BLOCKING, design.** Location: `internal/reedcli/retile_test.go:51`. `AnUnreadableRecordListsNone` writes the bytes `{` into `hubregistry`'s record file (`hubs.json`) by hand, which `PATTERN-test-stand-ins` forbids: "A record of another module is written by that module's own writer… The test edits no byte of either", and "How a module refuses malformed content is tested where its parser lives". The fix is to make the record unreadable with `permkit.Chmod`, as the pattern allows, or to drop the row. Evidence: `retile_test.go:51`, and `pattern/PATTERN-test-stand-ins.md:22-26`.
- **F2 — MEDIUM, design.** Location: `internal/reedcli/placewindowchild.go:195` and `internal/reedcli/retile.go:102`. No test covers the production wiring of other hubs into `place-window`, `retile` and `watch-window`. Removing `OtherBoltDirs` from `placementRequest` or `retileFlow` would leave every test green, and that wiring is what turns the fix on in production. The existing `placementRequest` test (`placewindowchild_integration_test.go:249-254`, tier 1) asserts the parent, mode and tile size but not `OtherBoltDirs`. A row there, and a matching assertion for `retileFlow`, would pin it. Evidence: grep found no `OtherBoltDirs` in any reedcli test.
- **F3 — LOW, design.** Location: `internal/kwinplace/flow.go:332`. No test pins that other hubs' places are read under the lock at each locked query rather than once per request, which `summary.md:26` states as a design decision. A row that writes another hub's entry from `h.onQuery`, between the first query and the locked query, would fail if the read moved outside the lock. Evidence: `flow.go:304-332` and `flow_test.go` (the `onQuery` hook).
- **F4 — NIT, design.** Location: `internal/reedcli/retile.go:46-50`. No test covers the fallback where a failing `UserStateDir` logs and lists no other hubs. Evidence: `retile.go:46-50`.

**Tool calls:**
1. Grep for the `regrid` helper, the `fabricengine` shortname I/O and `placementRequest`'s test: to confirm that the Regrid row reaches `OtherBoltDirs`, that the tier-0 reedcli test spawns nothing, and whether any wiring test asserts `OtherBoltDirs`.
2. Grep for the definition of the `regrid` closure in `watch_test.go`: the first grep did not find it.

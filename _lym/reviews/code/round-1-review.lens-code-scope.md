```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points of the board entry in the decision record.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds the board entry, and the record has no `Added after Discussion` entries.
- **G1 (Seen):** a placement or regrid by one hub must stop untiling another hub's lym windows on a shared desktop.
- **G2 (Idea):** `hubWindowsOn` in `planner.go` also matches the entries of the other hubs' places files.
- **G3 (Idea):** `hubWindowIDs` in `retile.go` also matches the entries of the other hubs' places files.
- **G4 (Idea):** those places files are read through the machine's hub registry, a reader `kwinplace` lacks today.

**Per change: the decision it traces to**
- **C1:** the `Request.OtherBoltDirs` and `RetileRequest.OtherBoltDirs` fields, and `readOtherPlaces` (`flow.go:41-43`, `retile.go:32-34`, `places.go:110-117`). Traces to G4, as the path the other hubs' places travel into `kwinplace`.
- **C2:** `PlanInput.OtherHubs`, the `hubWindowsOn` match, `rememberedIn`, and the `placeLocked` wiring (`planner.go:102-104,209-239`, `flow.go:332`). Traces to G2 and G1.
- **C3:** the `hubWindowIDs` signature taking `others`, and its callers in `Retile` and `Regrid` (`retile.go:155,279-291`, `watch.go:119`). Traces to G3 and G1.
- **C4:** `otherHubBoltDirs` and `otherHubBoltDirsIn` over `hubregistry.Live`, wired into `placementRequest` and `retileFlow` (`reedcli/retile.go:42-71,102`, `placewindowchild.go:195`). Traces to G4. `watch-window` reaches it through `retileFlow`.
- **C5:** doc comments, `kwinplace/doc.go`, `reedcli/doc.go` and the `retile` verb help. Forced by C2–C4, which make the "hub's own windows only" wording stale.
- **C6:** the new test rows `TestFlow_Place/AnotherHubsWindowKeepsItsZone`, `TestFlow_Retile/AnotherHubsWindowsKeepTheirZonesAndTakeRoom`, `TestFlow_Regrid/AnotherHubsWindowKeepsItsZoneAfterTheOthers` and `TestOtherHubBoltDirsIn`, plus the `seedOtherHub` helper. Forced by C2–C4.
- **C7:** the harness refactor in `retile_test.go:24-28`, where `retileWithin` now calls `retileRequest` and the nil-mode default moved into `watch_test.go:18-30`. Forced by C1, so a retile in the tests carries `OtherBoltDirs`.
- **C8:** commit `97634799c`, which re-breaks comment lines. Forced by C5, wording layout only.

**Per decision: the changes that build it**
- **G1:** C2 and C3, wired by C1 and C4.
- **G2:** C2.
- **G3:** C3.
- **G4:** C4, with C1 as its carrier into `kwinplace`.

**Findings:** none.

Every hunk traces to a goal point or is forced by one, and every goal point has a change that builds it. Nothing in the diff is unrequested scope, and no commit needs a `Pattern-Departure:` trailer.

Three judgments behind that, none of them a finding:
- **The registry is read in `reedcli`, not `kwinplace`.** The entry's "No such reader exists in `kwinplace` today" is an observation, not a placement mandate. `kwinplace` does read the places files itself, at `places.go:111-117`.
- **A hub absent from the machine record still takes no zone.** The summary admits this (`summary.md:27`). It is a limit of the registry route the entry itself prescribes ("read through the machine's hub registry"), not a gap against the entry.
- **The regrid can leave an empty zone where the closed window was** (`watch.go:92-94`, `summary.md:28-29`). The regrid makes no apply there, so nothing is untiled, and G1 asks only that windows not be untiled.

Tool calls: none; the inherited context held the decision record, the board entry, both diff pieces, the commit log and the summary.

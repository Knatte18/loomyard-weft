---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Both status files are now written by shed's own writers. `internal/testkit/shedfake` has no scripted producer, so the test declares its own `verdictProducer`. Each file is seeded with `loomshed.Seed`, since a shed seeds none. Batten's run stays running through a `Yield`, the child blocks on a `Stuck`, and `RecordHaltFacts` records the facts."
  - id: F2
    disposition: fixed-differently
    reason: "The in-flight check is in `InboxItems`, not in `readRuns`: the notice marker has no writer a view test can reach, since only the dobby's loop writes it. The case is a cancelled run row in `TestInboxItems`."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed condition still showed an earlier halt's facts when the newer stop appended no entry at the same row: a failed producer, or a refused restore. `haltEntry` therefore also requires a blocked or awaiting child and excludes a precondition-unmet error, which for a loom child never has an entry of its own (`internal/loomcli/drivewiring.go`, `PreconditionHaltsLeaveNoEntry: true`)."
  - id: F8
    disposition: fixed-differently
    reason: "An empty class alone does not mean a wait by design: a blocked halt the driver has not recorded has none either. Only an awaiting run with no class shows `waits`, held and unchased. A blocked or failed one shows `halt at <row>`, held and chased, as `unnamed` did before."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

## What changed

- **F1** `internal/viewcli/hubs_test.go`: the halted run's records come from a real shed and `RecordHaltFacts`.
- **F2** `InboxItems` gives no item for a run that is not in flight.
- **F3** `stopclass.Known` added; an unknown class is judged as `unnamed`.
- **F4** `filterURL` builds every filter link from the page's query, for all three panels.
- **F5** `internal/hubview/gateruns_integration_linux_test.go` (tier 1) reads a running farm listener's queue with a built farm server.
  The review left the tier and the binary unverified: `lymbin.BuildFarm` builds it, as `farmlisten`'s socket test does, and the test passes at tier 1.
- **F7** `readHalt` takes `Since` and the facts only from the entry the current halt left.
- **F8** Wait by design: `Halt.Awaiting` added.
- **F9** `LiveNotice.Since` doc and `docs/hub-view.md` say what the age is.
- **F10** A passed deadline reads `overdue <span>`.
- **F11** Negative elapsed and wait spans read as zero.
- **F12** The prime's asking sessions come as a run-list entry with no slug, named by strand.
- **F13** The package doc sentence is restored at the file-length cap.
- **F14** The two-row hubs tile is one line per hub.
  Its heading carries the path as a hover title, so two hubs of one shortname can be told apart.
  `TestValidateLayouts/HubsPanelFiltersUnreadable` rendered at a zero size and now renders at 4×4.
- `docs/hub-view.md` and `_lym/landing/summary.md` follow these; the description passes `lym loom validate-description`.

The gate with `--guards` passes, and `TestListHubs` and the farm listener test pass at tier 1.

### Red checks

Each failed with its covered code broken, and passes restored.

- `TestInboxItems`: in-flight skip removed (cancelled run's items listed), chase guard removed, prime naming removed, `Known` check removed (panic), and `Awaiting` dropped from `waits` (blocked halt read `waits at Plan`).
- `TestInboxPanel`: page query dropped from `filterURL`; overdue branch removed.
- `TestHubsPanelShowsRuns`: path paragraph kept in the two-row tile.
- `TestRunProgress`: both clamps removed (`-3s / 4m0s`, `waiting -3s`).
- `TestGateRows_ShowTheHubsRunOfItsListenersQueueReport`: farm `Expected` zeroed (no bar).
- `TestListHubs`: halt facts condition inverted (`inbox 0`).

No test covers the failed-stop and precondition-unmet conditions of `haltEntry`, or the reading of the prime's sessions.

## Self-check

- fix-code-consistency, MEDIUM, a batten-recorded halt read as `waits` with no chase: fixed. It reads `halt at <row>`, held and chased, as before this round.
  `readHalt` still reads the child's record alone, so facts batten records on its own status do not reach the inbox; that predates this round.
- fix-code-consistency, LOW, comments stale for a held wait: fixed.
- fix-code-consistency, LOW, comments not covering the prime's sessions: fixed.
- fix-code-consistency, LOW, summary's `hubs` bullet stale: fixed.
- fix-code-correctness, MEDIUM, stale facts after a halt with no entry at the same row: fixed.
- fix-code-correctness, MEDIUM, a failed or unrecorded halt read as `waits`: fixed.
- fix-proposal, MEDIUM, `waits` shown for halts that are not waits: fixed, with the same batten-record limit as above.
- fix-proposal, MEDIUM, stale facts at the same row: fixed.
- fix-proposal, LOW, two hubs of one shortname identical in the two-row tile: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.

# Hub view Now panels: hub run counts, gate runs and the attention inbox

The hub view's `Now` layout now shows what needs the operator and what the gate is doing.

- **`hubs` panel.**
  Each hub shows its run counts by run state, one line per run in flight with halted runs in red,
  and the count of inbox items the operator settles, linked to that hub's `Now` layout.
  Its smallest tile grows from 3×2 to 4×2, which keeps the counts, drops the run lines and shows each path only on hover.
- **`gate-runs` panel** (new, smallest 4×2).
  For every live hub it lists the tier runs waiting for or holding a local slot,
  those running or queued on the farm while the hub's farm listener runs,
  and those that ended in the last 24 hours, newest first.
  A running run shows its elapsed time against its expected time as a bar and as `elapsed / expected`;
  past its expected time the bar is full and amber with the overrun, and with no expected time the elapsed time stands alone.
  A waiting run shows its wait.
  Status and hub filters go into the URL; a tile of two rows shows only the runs in flight, with no filters.
- **`inbox` panel** (new, smallest 4×2).
  It lists, for the page's hub, the halts the operator settles, parent asks awaiting an answer, dobby notices,
  pull requests on the operator's word, asking sessions, and, muted and uncounted, the halts the operator does not settle.
  Items group by kind, oldest first, with the kind filter in the URL.
  A tile smaller than 8×4 shows one line per item, which opens its kind in the inbox.
- The shipped `Now` layout tiles the three panels, and `docs/hub-view.md` describes them.

Supporting changes:

- `view.yaml`'s `layouts` is now an open map: a layer's value replaces the whole key,
  so a file with fewer layouts or tiles than the default loads as written.
  A hub whose file sets `layouts` gains the new panels only by adding tiles for them,
  and a layout with a `hubs` tile narrower than four columns is now refused when it is opened.
- `gateslot.Waiter` carries the waiting holder's worktree, which `waiterOf` copies from the `Holder`;
  a ticket an older binary wrote reads without it, and the panel then names the waiter by its pid.
- `gateslot` exports the history the machine chooser reads its expected run times from:
  `RecentRunHistory` and `RunHistory.Expected`, which `ChooseMachine` now calls itself, and `RunRecord.TierKey`.
- `landingshed.ReadPullRequestFacts` reads a run's pull-request number, URL and whether it waits for the operator's word
  from the run's record, with no GitHub call.
- `dobbyengine.LiveNotices` reads the notices a run's episode marker holds for its child's current state.
- `stopclass.Known` reports whether a class read from a record has a settlement row.

## Design decisions

- **Reads that need the prime live in `viewcli`.**
  A run's records are found from the hub's prime location, and `hubview` never imports `internal/lymcwd`.
  So `Hub` carries a `ReadRuns` function the CLI builds,
  and `hubview` holds `HubRun`, `InboxItems`, `OperatorCount` and the panels.
- **The gate-runs panel reads by path.**
  The slot pool, tier-run records and farm listener record are found from the hub path, so `hubview` reads them itself.
  A holder record counts only while its lock is held, so a crashed run's leftover record shows nothing.
  The panel copies the listener's queue into its own `farmEntry` type,
  since only the farm route may import `internal/farmwire`.
- **Matching local and farm entries.**
  A local holder or waiter with the same worktree root and tier as a farm entry shows once, as the farm's.
  The root is the first directory below the hub, since a local holder may name the anchored directory inside its worktree.
  A farm entry whose worktree is not under the hub is left out.
- **Halts are judged at today's level.**
  A halt is the operator's when `stopclass.Settle` answers `operator` for its class and halt count at the row,
  at the level `hubgeom.AutonomyQuietly` reads for the run's own slug.
  A class this build does not know is judged as `unnamed`.
  So is a halt that recorded no class, except an awaiting one:
  that is a wait by design, which shows as `waits`, uncounted and with no chase time.
- **A run gives inbox items only while in flight.**
  A queued, landed or cancelled run gives none; the sessions of the hub's prime belong to no run and always count.
- **A pull request item needs the PR-Review row.**
  The record outlives the review, so an item shows only while the run's child is at PR-Review and the record wants the word:
  no continue asked and the review not ended.
- **Asking sessions come from the runs and the prime.**
  The inbox reads the sessions under each run's task worktree and under the hub's prime.
- **Notice ages are approximate.**
  The episode marker holds no time per notice, so a notice's age is the time since the run's notices last changed.

## Tests

- `TestHubsPanelShowsRuns` and `TestListHubs`: the `hubs` panel shows each hub's counts by state,
  its runs in flight with halted runs marked, and the linked inbox count.
- `TestGateRows_ShowTheHubsRunsInFlightAndOfTheLastDay` and `TestGateRows_ShowTheHubsRunOfItsListenersQueueReport`:
  the gate-runs rows show a held run, a waiting run named by its worktree, this hub's farm run with its host
  and a run that ended an hour ago.
  They leave out a holder whose lock is free, another hub's farm run, a run that ended 30 hours ago and a carried record.
- `TestRunProgress`: a bar at elapsed over expected, a full bar with the overrun, the elapsed time alone, and a wait.
- `TestReadPullRequestFacts` and `TestInboxPanel`: the pull-request facts are read from the run's record,
  and a pull-request item renders, with no GitHub client.

## Not in this change

- No inbox item has an action: settling, the answer form and `pr-continue` come later, and runs are named in plain text.
- A run another machine owns shows what this machine's copy of its records holds, not its pushed records.

## To check by hand

- No test takes `readPullRequest` in `internal/viewcli/runs.go` past its PR-Review check,
  so reading the record there and returning the pull request are uncovered, and nothing tests the item end to end.
- `seedHaltedRun` in `internal/viewcli/hubs_test.go` sets the beam's autonomy level:
  check that it does so through `configengine.Set`, not a hand-written config file.
- No test runs the pages in a real browser.
  Open the `Now` layout and check the bars, the amber overrun, the muted group and the filter links.
- No test holds a local slot or queue ticket beside a farm entry of the same worktree and tier:
  check that such a run shows once, with the farm's host.
- Reading a run's parent asks restores a missing live ask record from its tracked copy, as every reader of it does,
  so opening the view can write that file.

## Merge danger

**Door:** two-way
**Blast radius:** view

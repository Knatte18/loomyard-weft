# Hub view Now panels: hub run counts, gate runs and the attention inbox

The hub view's `Now` layout now shows what needs the operator and what the gate is doing, across every hub of the machine.

- **`hubs` panel.**
  Each hub shows its run counts by run state, one line per run in flight with halted runs in red,
  and the count of inbox items the operator settles, linked to that hub's `Now` layout.
  Its smallest tile is now 4×2, which keeps the counts and drops the run lines.
- **`gate-runs` panel** (new, smallest 4×2).
  For every live hub it lists the tier runs waiting for or holding a local slot,
  those running or queued on the farm while the hub's farm listener runs,
  and those that ended in the last 24 hours, newest first.
  A running run shows its elapsed time against its expected time as a bar and as `elapsed / expected`;
  past its expected time the bar is full and amber with the overrun, and with no expected time the elapsed time stands alone.
  A waiting run shows its wait.
  Status and hub filters go into the URL; the smallest tile shows only the runs in flight.
- **`inbox` panel** (new, smallest 4×2).
  The page's hub's halts the operator settles, parent asks awaiting an answer, dobby notices, pull requests on the operator's word,
  asking sessions, and, muted and uncounted, the halts another settler holds.
  Items group by kind, oldest first, with the kind filter in the URL.
  A smaller tile than 8×4 shows one line per item, which opens its kind in the full inbox.
- The shipped `Now` layout tiles the three panels, and `docs/hub-view.md` describes them.

Supporting changes:

- `gateslot.Waiter` carries the waiting holder's worktree, which `waiterOf` copies from the `Holder`;
  a ticket an older binary wrote reads without it, and the panel then names the waiter by its pid.
- `gateslot` exports the history the machine chooser reads its expected run times from:
  `RecentRunHistory` and `RunHistory.Expected`, which `ChooseMachine` now calls itself, and `RunRecord.TierKey`.
- `landingshed.ReadPullRequestFacts` reads a run's pull-request record, number, URL and whether it waits for the operator's word,
  with no GitHub call.
- `dobbyengine.LiveNotices` reads the notices a run's episode marker holds for its child's current state.
- `viewcli` gives each hub a reader of its batten runs, resolved from the hub's prime.

## Design decisions

- **Reads that need the prime live in `viewcli`.**
  A run's records are found from the hub's prime location, and `hubview` never imports `internal/lymcwd`.
  So `Hub` carries a `ReadRuns` function the CLI builds, and `hubview` holds the pure part:
  `HubRun`, `InboxItems`, `OperatorCount` and the panels.
  This moves part of the work into `internal/viewcli` and `internal/dobbyengine`, beyond the packages first planned.
- **The gate-runs panel reads by path.**
  The slot pool, tier-run records and farm listener record all sit under the hub's Bolt checkout,
  so `hubview` reads them itself from the hub path.
  A holder record counts only while its lock is held, through `Pool.Holders`, so a crashed run's leftover record shows nothing.
  The panel copies the listener's queue into its own `farmEntry` type,
  since only the farm route may import `internal/farmwire`.
- **Matching local and farm entries.**
  A local holder or waiter of the same worktree root and tier as a farm entry shows once, as the farm's.
  The root is the first directory below the hub, since a local holder may name the anchored directory inside its worktree.
  A farm entry whose worktree is not under the hub is left out.
- **Halts are judged at today's level.**
  A halt is the operator's when `stopclass.Settle` answers `operator` for its class and halt count at the row,
  at the level `hubgeom.AutonomyQuietly` reads for the run's own slug.
  lym's settles are passed as none, since the operator's verdict never depends on them.
  A halt that recorded no class is judged as `unnamed`.
- **A pull request item needs the PR-Review row.**
  The record lives on past the review, so an item shows only while the run's child is at PR-Review and the record wants the word:
  no continue asked and the review not ended.
- **Asking sessions are the runs' own.**
  The inbox reads the sessions under each run's task worktree; an orch's own session is not listed.
- **Tests.**
  The gate-runs test drives a real slot pool (a held slot, a holder record whose lock is free, a waiter's queue ticket)
  and real tier-run records 1 and 30 hours old plus a carried one, through `readHubGate`.
  It runs at the lowest tier, since file locks spawn nothing.
  The farm listener record has no writer outside a running listener,
  so the test hands `gateRows` the farm queue in the panel's own type, with one run of this hub and one of another.
  The pull-request read is tested in `landingshed` over records its own writer writes,
  and the inbox panel renders a pull-request item from a `HubRun`.
  The run reader is tested through the `hubs` panel over a hub fixture holding a halted run.

## Not in this change

- No inbox item has an action: settling, the answer form and `pr-continue` come later, and runs are named in plain text.
- A run another machine owns shows what this machine's copy of its records holds, not its pushed records.

## To check by hand

- No test runs the pages in a real browser.
  Open the `Now` layout and check the bars, the amber overrun, the muted group and the filter links.
- No test drives a live farm listener: check that a farm run of this hub shows once, with the farm's host,
  while it also holds a local queue ticket.
- Reading a run's parent asks seeds the live ask record from its tracked copy when the live one is missing, as every reader does.

## Merge danger

**Door:** two-way
**Blast radius:** view

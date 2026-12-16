---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: The proposed reset of the wait to 5 seconds once `lym farm watch` has run is not made. The loop ends on exit 0, so a reset after a run that exits 0 never takes effect. The wait starts at 5 seconds, doubles after each non-zero exit and caps at 60 seconds.
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: disputed
    ground: premise false
    rebuttal: A run of a pairing with no peer name never holds a lease. Every lease request goes through `admit`, which refuses a peer the policy does not approve, and the policy approves only peers it names. No holder with an empty peer exists, so no view shows a blank sending machine, and filtering such a holder would handle a state the code's own guarantees rule out.
    evidence:
      - internal/farmserve/connection.go:549
      - internal/farmserve/peers.go:55
      - internal/peerengine/policy.go:72
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer-report, round 1

F3 is a `decision`-class finding held by the parent and is left out.

## What changed

- F1, F2 (commit `gatecli: fix F1, F2`):
  - `internal/standalonestate` declares `HomeStateSubdir` and `LymDirName`, used by `stateRootFor` and `stateHomeFor`.
  - `internal/hubregistry` declares `HubPathKey`.
  - `farmHubRecords` is built from those constants, and the step-9 grep takes the key through a new `{hubkey}` placeholder that `renderFarmSetupScript` fills.
  - Step 9's inner PowerShell loop sleeps 5 seconds after the first failure, doubling to 60 seconds.
  - `pattern/PATTERN-daemon-wakeups.md` lists this wait.
    `cmd/lym/daemonwakeups_test.go` scans Go syntax for sub-second duration literals and tickers, so `internal/gatecli/farmssh.go` is not added to `unboundedWaitFiles`.
  - `TestRenderFarmSetupScript` checks `{hubkey}` is filled and that the back-off text is present.
  - Red-checked: `TestHubPathKey_MatchesTheEntrysJSONTag` fails with `HubPathKey` set to `hub_pathx` (`hubregistry_test.go:37`, tier 0 ran and failed), and passes once restored.
- F5, F8 (commit `hubview: fix F5, F8`):
  - `readFarm` returns `facts` on each error return after `readPeers`, and `farmPanel.Render` sets `Peers` and `PeersCause` before its early return on a `ReadFarm` error.
  - The `Render` comment and the `farm` row of `docs/hub-view.md` say a tile of two rows also shows one line per peer.
  - New row `AFarmThatDoesNotReadStillListsThePeers` in `TestFarmPanel`.
    Red-checked: with the `page.Peers` line removed the row fails (`farm_test.go:82`, tier 0 ran and failed), and it passes once restored.
- F8, second site (commit `docs: fix F8`): `docs/design/gui/spec.md` names the peer line at the smallest tile size.
  The consistency fork found this twin.
- F6 (commit `docs: fix F6`): `docs/gate-farm.md` says listeners and an own-user farm server restart as the new `lym`, and a farm user's server takes a new `lym` only from a caller's push or the next run of the peer setup script.
- F9 (commit `pattern: fix F9`): `pattern/PATTERN-sole-parsers.md` lists `peer-runs.json` with `farmserve.ReadPeerRuns`.
- F4: `_lym/landing/summary.md` reads `**Door:** one-way`, and `lym loom validate-description` accepts it.
  The file lies under `_lym`, so no commit holds it.

Every gate call (`lym gate test --guards` over the changed packages) passed before its commit, and `lym loom lint-comments` reported nothing.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency, LOW: F8's twin in `docs/design/gui/spec.md` still omitted the peer line. Fixed as proposed.

## Disputed

- F7, premise false: see the entry above.
  The finding's proposed filter in `scheduler.peerRuns` would guard a state `admit` rules out.

## Deferred

Nothing.

## Rulings

None reached this round.

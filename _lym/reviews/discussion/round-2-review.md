---
verdict: APPROVED
findings:
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    carries: F3
    location: _lym/discussion/decision-record.md:62
    summary: "D2 lets the stayWithNoFarm subtest PeersNoRecordApprovesAreNamed go because TestChoosePeer's row ApprovedPeersOutsideTheListAreUnlisted holds its farmcore case, and says TestFarmBar keeps gatecli's rendering of the peer bar; but TestFarmBar's only peer rows are PeerNoneApproved and PeerSSHUnmatched, so peerCause's PeerUnlisted cause, which names the unapproved peers Go fills in (internal/gatecli/farmpeer.go:130-137), is left untested once that subtest goes."
    fix: "In decision-record.md D2's Peer stay-here reasons bullet (lines 60-64), replace the sentence naming TestFarmBar with: A stayWithNoFarm subtest goes only once TestFarmBar in internal/gatecli/farmroute_test.go holds a row for its peer bar that asserts the values Go fills into the stay cause; for the not-approved case this is a new row whose peer is farmcore.PeerChoice{Bar: farmcore.PeerUnlisted, Unapproved: []string{\"<two names>\"}} and whose want, as a holds: prefix, names both unapproved peers and gate.farm.peers. The row uses TestFarmBar's existing peer field and holds: matching; any peer bar other than PeerChosen reaches peerCause through farmcore.RunBar's BarNoPeer (lymnet/farmcore/placement.go:105). Unverified: that the new row fails once peerCause drops choice.Unapproved from the cause; the card checks it red-first."
  - id: F12
    severity: LOW
    class: design
    origin: lens:existing-paths
    carries: F6
    location: _lym/discussion/decision-record.md:163
    summary: "D6's count bound covers only a card that adds a top-level test, but the test-count gate counts top-level test functions plus subtest calls (internal/testreach/testcounts.go:17-21), so D4's merge of TestPeerLinkDecidesWhichRunsReachAFarm and TestAnOwnUserRunnerTakesRunsOverThePeerLink, two top-level tests into one top-level test with two t.Run calls, raises gatecli's count by one in a card D6 asks to delete nothing, and that card fails its gate unless an earlier card already cut gatecli."
    fix: "In decision-record.md D6, replace the sentence at lines 163-165 with: The test-count gate counts a package's top-level test functions plus its subtest calls, a table's loop once (internal/testreach). A card whose folds, merges or step moves would raise that count in internal/gatecli or internal/reportengine past the merge base deletes in the same card enough of the tests they cover to keep it at or below; the merge of TestPeerLinkDecidesWhichRunsReachAFarm and TestAnOwnUserRunnerTakesRunsOverThePeerLink adds one, so its card deletes at least one test or subtest it covers, such as a stayWithNoFarm subtest that D2 lets go. The per-package deletion card takes the narrow tests no fold card removed."
prior:
  - id: F1
    status: resolved
    answer: "D2's farm fallback bullet now keeps TestFallbacksOverAScriptedFarm as a tier1 table and drops a row only when a tier0 row holds its decision and another kept row reaches the same path. The paths and budget re-run ends it names match runFarm, rerunOnFarm, rerunOnLocalSlots, rerunAfterFarm, runSkippedHere and rerunOnPeer in internal/gatecli/farmroute.go. runFallbackCase checks the order effects on every row, so each kept row keeps them. I accept the fixer's at-least-one-per-end variant."
  - id: F2
    status: resolved
    answer: "D7 reads lines and counts at the landing's merge base, names merged-in tests, and compares tier1 processes only when no parent merge brought tests. The report fields it cites exist: tier_runs.call_id and start, package_costs latest.measured set to the record start, and calls.skipped (internal/gatecli/report.go)."
  - id: F3
    status: open
    answer: "D2 now names TestFarmBar as holding gatecli's rendering of the peer bar, but TestFarmBar has no PeerUnlisted row, so deleting PeersNoRecordApprovesAreNamed still leaves a gatecli rule untested; carried as F11."
  - id: F4
    status: resolved
    answer: "D5 adds the alice@ assertion to TestFarmPair. resolveSSHTarget refuses any user but the farm user before writeMachineKey and ensureFarmToken (internal/gatecli/pair.go, internal/gatecli/farmssh.go). The assertion therefore fails a regression that refuses only root."
  - id: F5
    status: resolved
    answer: "D4 settles the merge as two subtests with their own newFarmRig, and the own-user skips gate only their subtest. D7 runs both calls on one host and states each call's skipped count from lym gate report's calls entry. I accept the fixer's variant."
  - id: F6
    status: open
    answer: "D6's added bound speaks of top-level tests only, while the gate also counts subtest calls, so the D4 merge card can still fail its own count gate; carried as F12."
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
    answer: "Settled by the added entry \"Order against farm-keep-runs-on-septim\"."
---

### [MEDIUM] TestFarmBar holds no PeerUnlisted rendering, so a deleted peer subtest leaves a gatecli rule untested

**Location:** `_lym/discussion/decision-record.md:62`

**Issue:** D2's peer bullet deletes a `stayWithNoFarm` subtest once a `TestChoosePeer` row holds its `farmcore` case.
`PeersNoRecordApprovesAreNamed` (`internal/gatecli/farmpeerlink_integration_linux_test.go:162-166`) sets `gate.farm.peers` to a name no record approves.
`TestChoosePeer`'s row `ApprovedPeersOutsideTheListAreUnlisted` (`lymnet/farmcore/peers_test.go`) holds that case, so the subtest goes.
The record says `TestFarmBar` keeps gatecli's rendering of the peer bar.
Its only peer rows are `PeerNoneApproved` and `PeerSSHUnmatched` (`internal/gatecli/farmroute_test.go`, the last two rows of its table).
`peerCause`'s `PeerUnlisted` branch (`internal/gatecli/farmpeer.go:130-137`) names the unapproved peers Go fills in.
D5 says such a value moves to a row, but after the cut no test asserts it, against the entry's done-when that no rule is left untested.
This is round 1's F3, left open by the claim its fix added.
The bound-breaker, interactions and walkthrough lenses each raised it.

### [LOW] D6's count bound misses subtests, so the D4 merge card can fail its own count gate

**Location:** `_lym/discussion/decision-record.md:163`

**Issue:** `internal/testreach/testcounts.go` counts a package's top-level test functions plus its subtest calls, and `checkTestCounts` (`internal/gatecli/testcounts.go`) fails a package whose count rises past the merge base.
Commit `ee8554667` states the same.
D4 merges two top-level tests into one top-level test with two `t.Run` subtests, so the count goes from two to three.
D6 only asks a card that adds a top-level test to delete what it folds.
The merge card adds none, so nothing makes it delete anything, and it fails its gate unless an earlier card already cut `internal/gatecli`.
This is round 1's F6, left open because its fix covers top-level tests only.
It stays LOW: an earlier fold card usually leaves room, and the gate shows the failure at once.

## Rejected

- interactions F-c (Open risks line and Q5 still open after the added entry): a new LOW finding on lines this round's fixes did not change, which an incremental round does not raise. The added entry already says it settles both, and F10 is resolved by it.
- bound-breaker LOW (D7's reason that `internal/reportengine` holds no `tier1` test): a new non-BLOCKING finding, which an incremental round does not raise. Gate tier 1 runs `LYM_TEST_TIER` 0-1, but `internal/reportengine`'s tests start no process or git call, so the figures stated as none are still right.

## Focus verdicts

- D2/D4 farm fallbacks: each rule `TestFallbacksOverAScriptedFarm` asserts stays in a kept row. A row goes only when a `tier0` row holds its decision and another kept row reaches the same path, and `runFallbackCase` makes its order checks on every kept row. No tier0 table holds the budget re-run ends or the moved-skip ends, so those rows stay. `TestFarmLeaseFlowsOnOneLiveFarm` keeps its own `noFarm` and listener rows, which share no row with the scripted ones. Not a defect.
- D7 and the D1 criterion: both calls run on one host, each call's skipped count is stated, merged-in tests are named, and the processes comparison applies only when no merge brought tests. Not a defect.
- D2 and D5: `TestChoosePeer` holds the peer-choice cases, but the gatecli rendering of `PeerUnlisted` is held by no kept test (F11).
- D4 step moves: the merged test keeps `finalize`, the own-user skips gate only their own subtest, and `TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree` stays unmarked. Not a defect.
- D5 kept tests: `TestFarmPair` with the added alice@ assertion fails a regression that refuses only root, since one `target.user` branch serves both cases. Not a defect.
- D6: every D5 deletion has a stated hand check, including one the report does not list. Only the count bound falls short (F12).

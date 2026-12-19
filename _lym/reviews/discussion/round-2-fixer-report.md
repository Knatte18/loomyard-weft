---
dispositions:
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

# Round 2 fixer-report — decision record

## Changes

- **F11** (fixed as proposed), D2's Peer stay-here reasons bullet in `_lym/discussion/decision-record.md`.
  The sentence that said `TestFarmBar` keeps the peer bar's rendering is replaced:
  a `stayWithNoFarm` subtest goes only once a `TestFarmBar` row asserts each value Go fills into the stay cause that the subtest asserts.
  For the not-approved case, the new row is `PeerChoice{Bar: PeerUnlisted, Unapproved: two names}` with a `holds:` want naming both peers and `gate.farm.peers`.
  The card checks it red-first against `peerCause` dropping `choice.Unapproved`.
  I checked the premise in the code: `TestFarmBar`'s only peer rows are `PeerNoneApproved` and `PeerSSHUnmatched` (`internal/gatecli/farmroute_test.go`).
  `peerCause`'s `PeerUnlisted` branch joins `choice.Unapproved` after `gate.farm.peers names` (`internal/gatecli/farmpeer.go:136-138`).
  `farmBar` maps `BarNoPeer` to `peerCause` (`internal/gatecli/farmroute.go:222-223`).
  The review left one fact unverified: that the row fails once `Unapproved` is dropped.
  It holds, because an empty `Unapproved` takes the `names no machine but this one` branch (`farmpeer.go:131-135`), and that text has no peer names.
- **F12** (fixed as proposed), D6 in the same file.
  The count bound now says the gate counts top-level tests plus subtest calls (`internal/testreach/testcounts.go:17-21`).
  It says a card whose folds, merges or step moves would raise either package's count deletes enough of the tests they cover to keep the count down.
  It also says the D4 merge adds one, so its card deletes at least one covered test or subtest, such as a `stayWithNoFarm` subtest.
  Each such subtest is a literal `t.Run` (`internal/gatecli/farmpeerlink_integration_linux_test.go:161-185`), so deleting one lowers the count by one.
- **Self-check changes** in the same file:
  - D2 now gives each peer subtest's case.
    The `PeerSSHUnmatched` row's `holds:` want widens to `, and gate.farm.peers is unset`, because both SSH subtests assert that key name (`farmpeerlink_integration_linux_test.go:179`, `:184`).
    The no-approval subtest asserts only static text (`:174`), so it goes under D5 as a wording pin.
  - D2's `RunBar` sentence is qualified with "on a hub whose farm switch is on" (`lymnet/farmcore/placement.go:105-106`).
  - D6 says the merge card adds D2's row or widened want before the subtest goes, unless an earlier card added it.

No test was added or changed: the target is a decision record, so nothing was red-checked.

## Self-check

- fix-consistency, MEDIUM: D2's new condition leaves unsettled how the no-approval and SSH subtests meet it. Fixed differently: I widened the `PeerSSHUnmatched` want and named the no-approval subtest as a wording pin. I merged this with fix-proposal's first LOW.
- fix-consistency, LOW: D6 names no card that adds the `TestFarmBar` row before the merge card deletes the subtest. Fixed: D6 now has the merge card add it unless an earlier card did. I merged this with fix-proposal's second LOW.
- fix-claims, LOW: the `RunBar` sentence holds only while the farm switch is on. Fixed: I added the qualifier.
- fix-proposal, LOW (×2): merged into the two fix-consistency entries above.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

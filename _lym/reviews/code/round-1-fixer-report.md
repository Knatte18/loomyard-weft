---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Built the deploy-in-flight signal. The proposed change to set awaitsRelease only while the mark stands was not made: awaitsRelease also lets the release gate call run on this machine (farmcore.awaitsOnlyTheRelease), so a release gate run outside a deploy would stop running here. The lock reading is a separate refusal field that waitsOutRelease alone reads."
  - id: F3
    disposition: fixed
---

# Fixer report, code review round 1

## What changed

- F1: `decideRoute` (internal/gatecli/farmchoice.go) gives an update's or deploy's refusal `farmcore.ReleaseWait` when the call has no local candidate and is not the release gate call.
  The unverified point, how long a farm's update takes in practice, was not measured;
  the 30-minute bound is above each of the 10-minute bounds the review read.
  The `ReleaseWait`, `decideRoute`, `placeTier`, `farmdoc.go` and `docs/gate-farm.md` text says so.
- F2 (fixed differently): a production deploy that signs releases holds a shared lock under the user state dir from before the install until it exits.
  `lymdirs` names it, `internal/netstate` holds and probes it, and `tools/deploy` takes it.
  The OS frees it when a deploy crashes, which answers the unverified point about a stale mark.
  `waitsOutRelease` requires it.
  The failure text says either that the running deploy is stuck or that none is running.
  `pattern/PATTERN-lym-files.md` and the change description are updated.
  The farm leaser moved from `farmroute.go` to the new `farmleaser.go`, since the change took `farmroute.go` past the 1000-line cap.
- F3: the `placeTier` comment names both `farmcore.ReleaseWait` cases.

Tests: the lack loop in `TestListenerLeaserFarm_AConnectedFarmThatTakesNoRunIsRefused` now has rows for a lack with and without a held deploy lock, and for a long update.

Red check: with the update case removed from `decideRoute` and the `deploying` condition removed from `waitsOutRelease`, that test failed.
It failed on the `verify` row with no deploy (route wait, wanted fail) and on the update row (route fail, wanted wait).
Both breaks were restored and the tree was clean before the self-check.

Not tested: `tools/deploy` taking the lock, since no test drives a production deploy.

Behaviour the parent may want to know: a call that meets the lack between two deploys, after one ended unsigned and before the next holds the lock, now fails after the redial grace.
This follows the goal's refusal when no deploy is in flight, and the change description states it.

## Self-check

- fix-code-consistency, LOW, `tools/deploy/doc.go` did not mention the lock: fixed.
- fix-code-consistency, LOW, the `internal/netstate/` line in `docs/overview.md` omitted the lock: fixed.
- fix-code-consistency, LOW, the change description's blast radius `gatecli` understated the reach: fixed differently.
  The validator takes one word, so it reads `farm`.
- fix-code-correctness, LOW, a gap between two deploys fails calls at once: fixed differently.
  The behaviour is what the goal asks, so the change is a statement of it in the change description, not in code.
- fix-code-correctness, LOW, the no-deploy failure text could be untrue after a release was signed: fixed.
  The text now says an already signed release reaches the peer once its farm reconnects.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

---
dispositions:
  - id: F1
    disposition: deferred
    reason: "Decision-class finding held by the parent, which must record one of the review's two choices: accept that the next launch's or restart's check start in Runner.checkTenterStart is the stop for a pulled change to _tenter/, as the change description's Limits section states, or build detection of the change at the Bolt pull. No ruling reached this round. The premise holds: internal/shuttleengine/tenter.go checks _tenter/ only at launch or restart."
  - id: F2
    disposition: deferred
    reason: "Decision-class finding held by the parent, which must record one of the review's two choices: add an entry accepting that the closed area keeps its machine-local grants file, as ruling arbiter-r1-9cd3e7 states, or build the area reading the hub-wide part of its grants from _tenter/ in Bolt, which widens this run into internal/areaengine. No ruling reached this round. The premise holds: internal/areaengine/grantsfile.go still loads the area's rules from a machine-local .grants.yaml file."
---

## Changes

Nothing fixed.
The review's two findings, F1 and F2, are both `decision`-class and held by the parent; both are deferred below.

## Self-check

No forks were spawned, since this round made no change for them to check.

## Disputed

None.

## Deferred

- F1: deferred to the parent's decision; the frontmatter's `reason` names both choices.
- F2: deferred to the parent's decision; the frontmatter's `reason` names both choices.

## Rulings

None reached this round.

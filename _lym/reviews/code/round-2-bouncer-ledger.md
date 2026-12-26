---
round: 2
ledger:
  - key: cleanup-removes-cache-under-run-granted-meanwhile
    rounds: [1]
    status: resolved
  - key: missing-dependency-held-parts-not-marked
    rounds: [1]
    status: resolved
  - key: go-module-name-glob-panic
    rounds: [1]
    status: resolved
  - key: readonly-directory-keeps-run-directory
    rounds: [1]
    status: resolved
  - key: remove-peer-holds-lock-blocks-grants
    rounds: [1]
    status: resolved
  - key: empty-order-leaves-files-used-after-order
    rounds: [1]
    status: resolved
  - key: unlistable-peer-stops-trim-and-undercounts
    rounds: [1]
    status: resolved
  - key: older-hub-ram-fallback-unreported
    rounds: [1]
    status: resolved
  - key: disk-root-outlives-farm-role
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: shared-wheel-removed-while-marker-lists-it
    rounds: [1]
    status: resolved
  - key: queued-request-granted-disk-after-off
    rounds: [1]
    status: resolved
  - key: identity-pruned-while-peer-files-remain
    rounds: [1]
    status: resolved
  - key: failed-ram-emptying-counted-done
    rounds: [1]
    status: resolved
  - key: disk-orders-compare-location-pointers
    rounds: [1]
    status: resolved
  - key: setup-scripts-not-updated
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: stale-ram-root-docs-and-help
    rounds: [1]
    status: resolved
  - key: identity-of-peer-doc-says-caches
    rounds: [1]
    status: resolved
  - key: storage-note-names-one-cause
    rounds: [1]
    status: resolved
  - key: unasked-test-local-rename
    rounds: [1]
    status: resolved
---

Round 1 raised 19 findings, mostly on the disk root's clean-up, both beside runs and in what it leaves behind.

Round 2 finds 17 of those keys resolved and no new one.
For `empty-order-leaves-files-used-after-order` the review accepts the fixer's narrower rule.

Two keys stay open:

- `disk-root-outlives-farm-role`: the arbiter ruled that it is built for a machine that drops its farm role while its peer service runs, with the gap for `lym peer leave` accepted. None of it is built. The review also finds that in own-user mode the join that drops the role stops the farm server itself, against the ruling's premise. This gates the loop.
- `setup-scripts-not-updated`: the arbiter ruled for no change. It stays open only because no added entry of the decision record settles it.

The round 2 review ran `lymnet/farmserve` at `tier0` (387 passed, 0 failed, 25 skipped) and no higher tier.

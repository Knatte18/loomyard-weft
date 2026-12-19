---
round: 2
ledger:
  - key: farm-fallback-rows-not-tier0-able
    rounds: [1]
    status: resolved
  - key: before-after-figures-base-across-parent-merge
    rounds: [1]
    status: resolved
  - key: missing-farmcore-case-untested-while-note-waits
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-pair-refusal-tries-root-only
    rounds: [1]
    status: resolved
  - key: peer-link-own-user-merge-and-skip-scope
    rounds: [1]
    status: resolved
  - key: fold-card-trips-test-count-gate
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: hand-check-misses-unlisted-deletions
    rounds: [1]
    status: resolved
  - key: fallback-cases-second-reader-live-lease-flow
    rounds: [1]
    status: resolved
  - key: unmarked-attempt-test-into-marked-flow
    rounds: [1]
    status: resolved
  - key: order-against-farm-keep-runs-on-septim
    rounds: [1]
    status: resolved
---
Round 1 raised ten findings. Round 2 found eight of them resolved and two still open.

The farm fallback table stays `tier1` with rows dropped only where another test holds them. The before and after figures are read at the landing's merge base. The order against `farm-keep-runs-on-septim` was settled by an added entry.

Still open:

- **Peer cause rendering (round 2 F11).** D2 lets a `stayWithNoFarm` subtest go on the strength of a `TestChoosePeer` row and says `TestFarmBar` keeps gatecli's rendering. `TestFarmBar` has no `PeerUnlisted` row. The round 1 fix added the claim that left this open.
- **Test-count bound (round 2 F12).** D6's bound covers added top-level tests only, while the gate also counts subtest calls, so D4's merge card can fail its own count gate.

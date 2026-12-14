---
round: 2
ledger:
  - key: floor-rule-in-engine-untested
    rounds: [1]
    status: resolved
  - key: stampless-slug-pruned-before-floor
    rounds: [1]
    status: resolved
  - key: weft-pull-ended-read-unbounded
    rounds: [1]
    status: resolved
  - key: no-floor-without-single-outside-parent
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: history-paging-and-floor-wiring-untested
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: local-commits-doc-wording
    rounds: [1]
    status: resolved
---
Round 1 raised six findings on the floor that bounds the ended-set walk.
Round 2 reports four of them resolved: the floor rule now sits in `fabriccore` with a tier0 table, a stampless slug absent at the tip lifts the floor, the weft pull path sets a floor, and the two doc comments are corrected.

Two stay open, neither gating:

- `no-floor-without-single-outside-parent` (F7): a head sharing no history with origin, or lines on distinct outside parents, still walks the whole history under the locks.
  The review reports ruling `arbiter-r1-df9c95` accepts the gap; it is carried only because no added decision-record entry can be quoted to resolve it.
- `history-paging-and-floor-wiring-untested` (F8): paging is now pinned, but the test ledger has no created stamps, so no test fails if the floor is dropped before the walk.

Round 2 also settled the lock context of the `goneEntryEnded`, `landingRunDone` and `readOriginEnded` callers: the review found none walks under the board or push lock, and raised no finding.

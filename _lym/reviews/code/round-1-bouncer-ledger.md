---
round: 1
ledger:
  - key: raddle-filed-drafts-still-offered
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: steps-warning-arrives-after-release
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: parked-part-filed-draft
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: beam-resume-releases-redrafted-part
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: release-parts-seam-not-required
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings, none BLOCKING.

- `raddle-filed-drafts-still-offered` (F1) is the one gating finding.
  A beam-shape row halted at `CreateBeam` or `ReleaseParts`, or a parked part whose park is lifted, leaves a raddle-filed draft that `planOffers` offers.
  The change description claims there is no such offer.
- `steps-warning-arrives-after-release` (F2) and `parked-part-filed-draft` (F3) are open choices that the review defers to the run's parent.
- `beam-resume-releases-redrafted-part` (F4) and `release-parts-seam-not-required` (F5) are local corrections.

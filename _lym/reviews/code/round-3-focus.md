---
round: 3
focus:
  - "Settle whether any comment, help text, doc or change description in the review range still says a beam only behind its parent is fast-forwarded at landing; check internal/beamcli/doc.go, internal/beamcli/mergeparent.go, the Long help of mergeParentCmd in internal/beamcli/cli.go and _lym/landing/summary.md against internal/landingshed/finalize.go (NoFastForward: true on the single landing) and internal/fabricengine/landingchain.go (a new commit written for every queue link)."
  - "Settle whether the rewritten text in those sites is accurate: the landing writes a merge commit, the beam keeps the parent's commit as an ancestor, and the change description's account of the light task and its Merge danger section still match the diff."
---

Round 2 left one BLOCKING finding on the fast-forward claims; round 3 reviews the correction commit.

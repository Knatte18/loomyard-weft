---
round: 1
ledger:
    - key: head-move-during-build-signs-wrong-tree
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: release-gate-tests-moved-tree
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: head-move-before-stamp-still-halts-land-row
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: release-source-test-passes-by-construction
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 (F1 to F4, in ledger order).
The diff moved the reading of the release's commit to before the build and the gate.
The first three findings concern a checkout HEAD that moves during a deploy: during the build the signed commit may not match the binary, during the gate the tested tree is not the signed one, and before the stamp the deploy still fails and halts the Land row.
The proposed fixes share one route: compare HEAD with the read commit before signing, and exit 0 with no release when it moved.
That route rests on a claim the review marks unverified: that every HEAD move during a deploy is followed by a deploy of the newer commit.
The fourth finding is that the new test does not pin the ordering in `run`.

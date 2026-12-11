---
round: 2
ledger:
    - key: file-length-ratchet-no-budget
      rounds:
        - 1
      status: resolved
    - key: disallowed-override-check-never-refuses
      rounds:
        - 1
      status: resolved
    - key: cards-12-13-missing-after-edges
      rounds:
        - 1
      status: resolved
    - key: held-round-test-override-not-reaching-roundheld
      rounds:
        - 1
      status: resolved
    - key: package-docs-still-say-accept-held-at-full
      rounds:
        - 1
      status: resolved
    - key: overview-sentences-still-say-role-rules-name-levels
      rounds:
        - 1
      status: resolved
    - key: role-beams-cancel-step-no-row
      rounds:
        - 1
      status: resolved
    - key: set-autonomy-text-places-override-in-run-settings
      rounds:
        - 1
      status: resolved
    - key: card8-records-row-duplicates-card10-tier1
      rounds:
        - 1
      status: resolved
    - key: card8-tier0-estimate-mismatch
      rounds:
        - 1
      status: resolved
    - key: card7-dobbydeps-no-file-length-budget
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised ten findings, F1 to F10. The round 2 review marks all of them resolved, so each key is carried forward as resolved.

Round 2 raised one finding, F11. It is a BLOCKING design finding. Card 7 changes `internal/beamcli/dobbydeps.go`, which has a ratchet entry of 1306 lines, and gives it no file-length budget. F1 asked every ratchet-listed file a card changes to carry a budget, and this is the one file that fix missed. It is filed as a new key, and its fix is mechanical.

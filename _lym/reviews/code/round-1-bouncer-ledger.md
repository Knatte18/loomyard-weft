---
round: 1
ledger:
    - key: configreg-desktop-machine-keys-keep-retired-tiling
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: close-watch-moves-windows-into-freed-tile
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: mode-next-from-last-desktop-untiled-beside-free-tiles
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: grid-wording-left-in-window-command-docs
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: arm-unload-failure-leaves-unrecorded-script
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: arm-verb-waits-exceed-opener-timeout
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: duplicate-arm-report-unknown-kind-assertion
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: merge-danger-blast-radius-too-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 reviewed the change from building grids to filling the standing tiling, plus the pre-launch arm.
The review traces the diff to every goal point of the board entry.

The blocking item is a test in `configreg` that still expects the retired tiling keys.
The two MEDIUM items are behaviour against the entry: a close seats untiled windows into free tiles,
and mode `next` from the last desktop skips that desktop's free tiles.
The LOW items cover leftover grid wording, two edges of the arm script's lifetime, a duplicate assertion
and the blast radius in the change description.

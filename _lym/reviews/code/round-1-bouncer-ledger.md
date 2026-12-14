---
round: 1
ledger:
  - key: moving-exemption-unseated-window-covered
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: all-desktops-window-never-covers
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: retile-help-states-old-free-tile-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: freetiles-doc-overstates-moving-exemption
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: covering-ignores-window-output
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

## Round 1

Five findings, all first raised in this round: none BLOCKING, two MEDIUM, three LOW.

- `moving-exemption-unseated-window-covered`: `planSeats` (`internal/kwinplace/seat.go`) and `planRetile` (`internal/kwinplace/retile.go`) exempt every candidate from covering before knowing which ones get a tile.
  A candidate that stays put can have another window snapped over it.
  The fix changes the planning approach and a design decision that accepted the gap.
- `all-desktops-window-never-covers`: `freeTiles` (`internal/kwinplace/snapshot.go`) skips a window whose desktops list is empty.
  The review marks as unverified that KWin reports an empty list for a window on all desktops.
- `retile-help-states-old-free-tile-rule`: the long help in `internal/reedcli/retile.go` omits covering windows.
- `freetiles-doc-overstates-moving-exemption`: the `freeTiles` doc says moving windows take up no tile, though only covering is exempted.
- `covering-ignores-window-output`: `freeTiles` checks geometry alone, not the window's output.

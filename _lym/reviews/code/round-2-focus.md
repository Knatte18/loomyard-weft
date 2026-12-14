---
round: 2
focus:
  - "In internal/kwinplace/seat.go planSeats and internal/kwinplace/retile.go planRetile: is any window that ends up without a tile, and so stays where it is, still ignored as a covering window, so that another window can be snapped over it? Check that any repeated planning terminates, that the reported unplaced reasons stay correct across repeats, that the change description's design decisions match the behavior, and that the cases in internal/kwinplace/seat_test.go and retile_test.go would fail without it."
  - "In internal/kwinplace/snapshot.go freeTiles: which open, non-minimized windows cover a tile with respect to desktop and output? Settle it for a window whose desktops list is empty (compare how query.js reports w.desktops and how flow.go logPlaced reads an empty list) and for a window on another output whose frame spills over a tiling-output tile, against what the decision record's Design asks for."
  - "Do the statements of the free-tile rule agree with the code: the freeTiles doc comment in internal/kwinplace/snapshot.go, the kwinplace package doc.go, and the retile long help in internal/reedcli/retile.go?"
---

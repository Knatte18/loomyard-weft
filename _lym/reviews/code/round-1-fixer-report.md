---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "planRetile and planSeats replan as proposed, but a window also never covers a tile for itself. The proposed planSeats loop leaves a window unseated on a one-tile desktop when an earlier window had taken the tile it stands over: pass two drops it from moving, so it covers its own tile, and nobody is seated there. The proposed seat row (nothing snapped) is replaced by one where the standing window is seated into its own tile."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: `planSeats` (`internal/kwinplace/seat.go`) and `planRetile` (`internal/kwinplace/retile.go`) drop a window with no tile from `moving` and plan again until a pass drops none.
  Both take their tiles through the new `firstFreeTileFor` (`internal/kwinplace/snapshot.go`), which exempts the asking window from covering.
  The change description's design decisions, `doc.go` and the `Retile` doc state this.
- F2: `freeTiles` counts a window with an empty `desktops` list as on every desktop.
  The review marked this unverified; KWin's own `/usr/share/kwin-wayland/scripts/minimizeall/contents/code/main.js:14` reads `!window.desktops.length` as on the current desktop.
- F3: the `retile` help states the covering rule.
- F4: the `freeTiles` doc says `moving` windows cover no tile.
- F5: `freeTiles` takes `tilingOutput` and counts only windows on it.
- Tests added: `TestPlan/AnUntiledWindowOnEveryDesktopCoversATileHere` (F2), `TestPlan/AnUntiledWindowOnAnotherScreenCoversNoTile` (F5),
  `TestFlow_SeatUntiled/NoWindowFromAFullDesktopIsPutOverOneThatStandsOnTheOnlyFreeTile` and `TestFlow_Retile/AWindowStandingOnTheOnlyTileOfItsHomeTakesItOverAnEarlierKey` (F1).

Red checks, all tier 0:

- With the replanning, the empty-desktops clause and the output clause removed, each of the four new rows failed:
  the two `TestPlan` rows got the wrong tile, the seat row snapped `w2` over the standing window, and the retile row retiled `t1` over it.
- With only the self-exemption removed, the seat row ran no apply and the retile row retiled nothing.

The gate (`lym gate test --guards` over `internal/kwinplace` and `internal/reedcli`) passed after the last change.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency C1, LOW (the help gives no exception for the window standing over the tile): fixed.
- fix-code-consistency C2, LOW (`doc.go` misstates how a window dropped from `moving` covers): fixed.
- fix-code-consistency C3, LOW (the key-order rule omits that a standing window takes its tile first): fixed in `retile.go`, `doc.go` and the help.
- fix-proposal P1, LOW (a window KWin assigns to another screen may spill over a tile and no longer covers it): disputed, every fix worse.
  Counting it again restores what F5 reports: the record counts a window "on that desktop and output" (`_lym/reviews/code/round-1-review.md:81`).
- fix-proposal P2, LOW (the help's covering rule lacks its exception): fixed, the same change as C1.

## Disputed

No review finding is disputed; P1 above is a self-check finding.

## Deferred

Nothing is deferred.

## Rulings

No parent ruling reached this round.

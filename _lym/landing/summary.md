# Forget a window's home once its desktop no longer exists

A window whose remembered home desktop has been removed is counted from its parent window's desktop instead.
When the parent's place is unknown, the window is placed on the current desktop as a stand-in anchor,
and a window placed that way takes no home.
Before this change the placement then kept the removed desktop as the window's home:
`updatePlaces` cleared a gone home only inside the branch that rehomes the window on the desktop it landed on,
and a stand-in anchor skips that branch.

`updatePlaces` in `internal/kwinplace/places.go` now forgets a home that is no longer a desktop, and its order key with it, before deciding the new home.
A window placed from its parent's desktop still takes the desktop it lands on as its new home;
a window placed on a stand-in anchor is left with no home, as one that never had a home is.

## Design decisions

- The gone home is cleared rather than replaced by the stand-in desktop.
  A window placed on a stand-in anchor takes no home by design, since that desktop is a guess, and a removed desktop never returns under its id.
  Keeping the gone home had no effect on where the window goes next, so clearing it leaves placement unchanged and removes the stale entry.

## Tests

A new `TestUpdatePlaces` row, `GoneHomeIsForgottenUnderAFallbackAnchor`, places a window whose home is gone on a stand-in anchor and expects it settled with no home.
It fails on the code before this change, which keeps the gone home and its order key.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace

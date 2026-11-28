# Forget a window's home once its desktop no longer exists

A window whose remembered home desktop had been removed could keep that desktop as its home after its placement was recorded.
`updatePlaces` replaced a gone home only where the window also took a new one, so the old home stayed in two cases:

- the window was placed on a stand-in anchor, the current desktop used for want of its parent's place;
- the report had no single landed desktop, as when nothing was moved and the window sits on several desktops or on all.

The placed window's gone home is now forgotten, together with its order key, whether or not it takes a new one:

- Placed on a stand-in anchor, it is left with no home, as any window placed there is.
- Recorded on no single desktop (on several or on all), it is also left with no home.
- Otherwise it takes the desktop it lands on as its home, as before.

Where a window is placed does not change, since the planner already treats a home that is no longer a desktop as no home.
The difference is that the window's entry in the places file no longer has the removed desktop as its home.
With no landed desktop, the entry's last-seen desktop can still name it.
Only the placed window's entry is affected; other worktrees' entries are not checked for gone homes.

The package doc and the `updatePlaces` doc comment state the rule,
and `TestUpdatePlaces` gains a case for the stand-in anchor and one for a window with no landed desktop.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace

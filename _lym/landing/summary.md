# Keep a chase wait from silencing other stalls at its place

A wait set with `lym beam chase-wait` answers the one stall it names.
The stall under that wait still covered later stalls at the same stop or row,
so a later stall such as a new arbiter stall at a waited halt went unchased while the wait stood.
Unanswered questions were already exempt, and a waited idle or row-overrun stall covered only those two kinds.

A chased stall under a wait now covers no other stall.
A stall it already covered is uncovered once the wait is set, and its chase interval counts anew from then.
A chased stall with no wait covers as before.

The `beam.halt_chase_min` description in the dobby's config template now also names the chase of a run
that a pause lym set on its own has held past the quiet window.

## Merge danger

**Door:** two-way
**Blast radius:** dobby

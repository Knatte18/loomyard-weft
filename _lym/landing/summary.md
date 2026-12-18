# Let a raddle proposal depend on another hub's entry

A part's `depends_on` in a raddle proposal now takes `<hub shortname>:<slug>`, an entry on the board of a hub that
`lym creel hubs` lists, and Raddle-File files that wait unchanged, as `lym board set-deps` already accepts it.
Before, such a value was reported as `depends-unknown`,
and listing it in `board_checked` passed the check only for the filing to drop the wait silently,
so the part could start before the work it waited on existed.

## Design decisions

- `hubboard.CheckForeignDependency` judges the value.
  The proposal check fails it as `depends-unknown` when it is malformed, the hub is not listed,
  or that hub's board does not read or holds no entry of the slug.
- A filing checks only the form and the hub, since a done entry may have been pruned from the other board by then.
  An entry removed without this board having seen it done is marked gone,
  and its wait stays until `lym board set-deps` drops it.
- An entry that is already done on the other hub passes, unlike a local one, which fails as `depends-landed`.
- A `board_checked` slug naming another hub's entry is neither reported as landed nor dropped.
- The board that raddle runs open now carries the other-hub lookups, so its writes accept such a wait.

## To check

- The filing check re-reading a pruned foreign entry, in `ForeignDependency` (`internal/loomcli/raddlecontext.go`):
  the code skips that read at filing, but no run has confirmed it.
  File an approved proposal whose foreign entry was done and pruned after approval, and see that the filing succeeds.
- `CheckForeignDependency` and its wiring have no test of their own,
  so a proposal that waits on a real second hub's entry is worth proposing and filing by hand.

## Merge danger

**Door:** two-way
**Blast radius:** raddle

# Let a raddle proposal's depends_on name another hub's entry

A raddle proposal's part may now wait on an entry of another hub, named `<hub shortname>:<slug>`, the form `lym board set-deps` already takes.
Before, `raddle-propose` refused such a value as `depends-unknown`.
Listing it in `board_checked` passed the check, but Raddle-File then dropped the wait, because it kept only dependencies its own hub holds.
The part was filed without the wait and could start before the entry it needs existed.

- `raddleparser.BoardContext` gains `ForeignDependency`, which reports whether a `depends_on` value names another hub's entry and, for one, why it does not check.
  `Check` judges such a value only through it: a value it refuses is a `depends-unknown` finding naming the cause and the way forward.
  A nil `ForeignDependency` admits no such value, as before.
- `hubboard.CheckForeignDependency` checks the value against the board of a hub `lym creel hubs` lists: the form, the hub, the hub's board read, and the slug on that board.
  `loomcli` wires it into the raddle check's board context.
- `boardengine`'s raddle filing keeps a `<hub shortname>:<slug>` dependency instead of dropping it.
  The filing board in `loomcli` now carries the other-hub seams through the newly exported `hubboard.SetForeignHubSeams`, so the write's own check of waits on other hubs passes the wait and records what that hub's board holds of it.
- `contracts/specs/raddle-proposal-spec.md` names the new `depends_on` form and when `depends-unknown` refuses it.

## Design decisions

- A done entry on the other hub's board passes the check.
  The board marks such a wait met on its first read, so it holds nothing back, and the other hub's done state is not mirrored into a `depends-landed` finding.
- The `<hub shortname>:<slug>` parsing stays in `boardengine`.
  `raddleparser` takes only the yes/no and the reason through its context function, so the separator lives in one place and the leaf package imports nothing new.

## Not run by hand

No live raddle run filed a part with a wait on another hub's entry.
The check and the filing are covered by `raddleparser` and `boardengine` table rows, and `hubboard.CheckForeignDependency` reads this machine's hub registry with no test of its own.

## Merge danger

**Door:** two-way
**Blast radius:** raddle

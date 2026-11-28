---
round: 1
focus:
  - "internal/kwinplace/retile.go planRetile, against the entry's `It moves only lym windows of the hub`: trace which windows other than the grid's members an apply moves or re-zones, including other hubs' windows, non-lym windows, and this hub's windows that were reported not placed (placing, mode off, mode unreadable, no zone left). Settle whether each outcome agrees with the entry, the report, the verb's help and the package doc."
  - "internal/kwinplace/retile.go planRetile, capacity and the multi-desktop plan: all grids are planned from one snapshot. Walk the cases where a hub window sits on one desktop but is homed on another, where it overflows a full home, and where an apply for one desktop fails after another desktop was planned without that window. Settle whether any window ends up overlapped, hidden, uncounted or missing from all three report lists."
  - "internal/kwinplace/retile.go Retile, success of an apply: compare how flow.go placeLocked treats the result of Apply with how Retile treats it, and settle whether a window can be reported `retiled` and recorded as last seen on its home without having landed there."
  - "internal/kwinplace/retile.go, reading of stored entries: check windowIn, Entry.Settled and the places keys against how the placement flow writes them. Cover a stale or never-settled entry, two entries matching one window, the prime's key against reedcli/retile.go's empty-slug mapping, and recordRetiled's PID guard. Also check what the next placement does with the state a retile leaves behind."
  - "internal/kwinplace/retile.go, failure and time bounds: check how long the placement lock is held across the applies, what a placement waiting on it does then, and what the caller is told when the context ends or an apply fails part way (including the report returned with an error and the unrecorded landed windows)."
  - "internal/reedcli/retile.go and cli.go: check the verb's refusals and their way forward (outside a hub, session without KWin), the skipped group pre-run, the reworded errors of windowPlacementMode as place-window surfaces them, and whether the repository's own rules for a new CLI verb (constraints document and the docs it names) are met in this diff."
  - "internal/kwinplace/retile_test.go and the other changed tests: settle which added behaviors have no coverage (the reedcli verb and its mode mapping among them), whether any test duplicates another or computes its expected value as the code does, and whether any pre-existing assertion was loosened."
  - "_lym/landing/summary.md: check its claims against the diff, including the `two-way` door and the `kwinplace` blast radius given the changes in reedcli and apply.js."
---

Seed focus for round 1, taken from the board entry and a first read of the diff.
The entry's `Open` items (verb name and scope, a desktop-bar button) were left to the writer.

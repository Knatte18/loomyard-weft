---
round: 1
focus:
  - "internal/hubgeom/primeofhub.go against the record's first Wanted bullet: the bullet names two ways a child qualifies (the hub's own repository as the hub registry records it, or a weft sibling) and the code tests only the records sibling. Settle whether that meets the bullet, including a hub or child that is the hub's own but has no records sibling on disk, and a foreign checkout that does have a `-weft` directory beside it."
  - "internal/hubgeom/primeofhub.go, second Wanted bullet: claimants are collected as base names from fabricengine.PrimeName and deduplicated, then joined to the hub by lymcwd.NamedWorktree. Settle whether two distinct main worktrees can collapse into one name, or a main worktree outside the hub can be reported or resolved as a child of it (for example a child that is a linked worktree of an outside repository and has a records sibling)."
  - "Callers of PrimeOfHub (internal/machinecli/cli.go, setup.go, forget.go, internal/peercli/link.go, cmd/lym/hubfacts.go, internal/viewcli/hubs.go): settle whether any of them relied on a prime resolving without a records sibling, and whether the two new error texts give a correct and sufficient way forward through each, including viewcli's refuseWithoutPrime wrapping."
  - "internal/hubgeom/geometry_integration_test.go: settle whether the new subtest would fail on the pre-change code for the reason in the record's Seen section, whether its two-prime setup exercises the case the second Wanted bullet describes, and whether its early return and cleanup leave the later steps over the shared hub unaffected."
---

Initial focus for a single-commit change to the prime resolver, its package doc and its integration test.

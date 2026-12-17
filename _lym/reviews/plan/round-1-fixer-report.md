---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The two constants are declared in card 2 instead of card 3: card 2 compares against them and runs first. Cards 3, 21, 22 and 23 list card 2 under After. Cards 3, 21, 22, 23 and 24 build their module paths from the constants."
  - id: F2
    disposition: deferred
    reason: "The parent's ruling keeps cards 14 and 21 as written, so there is no change to make."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed grep misses walks that take their options through a variable and lists rooted walks whose Roots sits on a later line, so card 21 searches for scankit.Walk( and judges each hit by its roots. The tier tags line and the hermetic git line name lym owners too, so cards 21 and 3 cover them."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F1: card 2 creates `scankit.NetworkModuleDir` and `scankit.NetworkModulePath` and compares against them.
  Card 3's two directory constants are built from the first, and cards 3, 21, 22, 23 and 24 spell module paths through them.
- F3: card 21 gains the search over unrooted walks, the counterpart lines for the tolerant records, tier purity and tier tags scans,
  and their Edit targets; card 3 names `testmain.Main` in the hermetic git line.
- F4: card 1 gains the three proposed targets and the other readers and comments that name `tiergate.Require` as how a test names its tier.
- F5: card 11 creates `internal/netstate/doc.go` and edits `docs/overview.md`.
- F6: card 17 has `deriveTargetSet` call `NestedModules` before it lists any module.
- F7: card 6 states the `spawn.Run` rule in `Command`'s doc comment, and card 22's bound names the unlogged path.

`lym loom validate-plan` passes.

## Self-check

- fix-consistency, MEDIUM, card 21's search misses walks: fixed.
- fix-consistency, LOW, card 11's "being moved" wording: fixed.
- fix-claims, MEDIUM, the tier tags line names `tiergate.Require`: fixed.
- fix-claims, LOW, card 21's search: fixed, merged with the fix-consistency finding.
- fix-claims, LOW, card 11's wording: fixed, merged.
- fix-proposal, MEDIUM, card 21's search: fixed, merged.
- fix-proposal, LOW, card 11's wording: fixed, merged.
- fix-affected-set, LOW, further places name `tiergate.Require`: fixed.
- fix-affected-set, LOW, card 21's search: fixed, merged.

## Disputed

None.

## Deferred

- F2: the ruling leaves no change to make.

## Rulings

- F2: the parent's decision record entry "F2: farmkit may import the module kit until lymnet-farm-layer moves it" makes `internal/testkit/farmkit` a temporary exemption from D5 and keeps cards 14 and 21 as written.
  No change made; the cards and the overview's shared decision already say this.
  No message to the parent about the ruling.

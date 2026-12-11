## Goal

```markdown
## Seen

Commit 5199821a0 narrowed Finalize's landing gate to the packages the change reaches from its merge base and their dependents, at every tier,
and moved the whole-tree run to the periodic board-tidy upkeep.

## Operator decision (2026-12-11)

Finalize runs every tier over the whole tree at each landing, as before 5199821a0.
What a change impacts is hard to know, so the last step runs everything;
a failure the reach analysis misses must stop the landing, not surface later on main.

## Change

Revert the narrowing of 5199821a0 in `internal/landingshed`, `internal/gatecli`, `internal/gatecore`, `internal/gateslot`, `internal/verifytree` and the patterns it changed,
so Finalize's tiers 1 and 2 run over the whole tree again, with tier 0's narrowing as it stood before.
Keep the board-tidy run's upkeep step only where it does not stand in for the landing gate; drop what was added as that stand-in.
Work done on top of 5199821a0 since it landed stays; resolve each conflict in favour of it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-b36894 -->
- Ruled by arbiter on 2026-12-11, on finding F1, at round 1 at Code-Bouncer of run finalize-whole-tree-again: Choice (b): tiers 1 and 2 always run over the whole tree at Finalize's landing gate, and tier 0 keeps its narrowing. In internal/landingshed/finalize_narrowing.go#narrowedGate, drop the fz.mergedUpToDate case and set gate.tier0Base = fz.mergeInBase whenever fz.mergeInBase != "" && gate.keyRunsWhole(finalizeName) && fz.changeTrustsNarrowing(). Delete what then has no production caller: verifyGate.passedByAnotherCall, verifyGate.treePasses and its wiring in newVerifyGate, verifytree.PassesOnTree and its doc.go line, the overDiff field and its gateCall case, and gateslot.DiffCall if a grep finds no other production caller. Rewrite the up-to-date rows of TestFinalize_NarrowsTheGateToTheDiff to want tier0Narrowed, drop the PassesOnTree assertions in TestVerify_PerCommandRecord, and reword the docs that describe the --diff landing path (internal/landingshed/doc.go, finalize_narrowing.go's doc, pattern/PATTERN-gate-slot.md's Finalize bullet, the gate template's finalize text, the gatecli doc.go line). Under this ruling F3's claims hold and F3 needs no change.
<!-- /lym:ruling arbiter-r1-b36894 -->

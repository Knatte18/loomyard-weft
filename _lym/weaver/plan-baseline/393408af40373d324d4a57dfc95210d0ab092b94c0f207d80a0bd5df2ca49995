---
format: 5
approved: true
language: go
---

# Plan: Fabric core: anchors, records store, commit, trailers and index move to the core; import guards, PATTERN close-out and remeasure

This is part 7 of the fabric core restructure, the close-out (D9).
The rules of the trailers and the correspondence index, of `Commit`, of the anchor marker, stop, target, move record and anchor change, of the one-repository layout and probes, and of the records reads move from `internal/fabricengine` into `internal/fabriccore`, each tested by tier0 rows over made-up facts while the engine keeps the git reads, locks, guards and mutation records (D2 to D6).
`Commit`'s secret-path refusal becomes a pre-lock snapshot fact the engine fills from `internal/secretpath`'s matcher.
The cross-verb tests shrink, the test imports of modules above fabric go, and two tier0 guards close D12 and D13.
`PATTERN-fabric-boundary`'s line changes and `PATTERN-fabric-core` is added beside the guards, and a remeasure doc records the result (D10).

## Card Index

1 — trailer-and-correspondence-rules — move the trailer formatting, parsing and validation and the correspondence rebuild and walk into the core
2 — commit-flow — run `Commit` as a core flow with the secret-path hits as a pre-lock fact
3 — anchor-rules — move the anchor marker, anchor stop, target and move record rules into the core
4 — anchor-change-flow — run an anchor change's kind, landed verdict, steps and undo as core rules and action lists
5 — records-layout-rules — move the records store layout, one-URL clone and weft probe rules into the core
6 — records-reads-rules — move the records tag order, set-aside paths and first-parent positions into the core
7 — above-fabric-test-imports — drop the five fabricengine test imports of modules above fabric
8 — cross-verb-test-cut — run the live-state matrix at one anchor, cut the one-repository lifecycle and drop-local tests to what no other test guards, and drop a dead test alias
9 — import-guards — add the tier0 guards on fabric's test imports and production closure
10 — pattern-close-out — change `PATTERN-fabric-boundary`'s line, add `PATTERN-fabric-core` and close the chain's test-only-code allowance
11 — remeasure-doc — measure fabric's test time before and after the restructure

## Shared Decisions

- **Engine functions with many callers keep their signatures.**
  `treeAnchor`, `originNamespaceAt`, `refuseEmptyOwnMarker`, `weftAnchorStop`, `MoveInProgress` and the other engine functions most verbs call keep their signatures; their bodies read the facts and ask the core.
  This moves every rule to the core without touching the verbs of earlier parts, which the D9 review criterion keeps out of this part's diff.
- **Messages keep their text and their error type.**
  Every message a moved rule words keeps today's text byte for byte (D5).
  A rule whose error an action runner returns stays a plain error and not a `*fabriccore.Refusal`, because `outcomeClassOf` would class a refusal as refused instead of failed and change what a flow decides.
- **The core takes names it cannot import as arguments.**
  The marker file name, `fabricengine.SecretPathsKey` and `gitrepo`'s commit and namespace types are fabric facts the engine passes; the core stays on the standard library and `internal/fabriclayout`, as `PATTERN-leaf-packages` holds it.
- **The guards' forced edits in other concerns' test files.**
  D12 has this part add a guard that fails on every barred test import, and five `internal/fabricengine` test files of earlier concerns (code tip, replay, spawn, landing and the one-repository lifecycle) still import a module above fabric.
  Card 7 changes those files, test code only, so the guard can pass; this departs from the review criterion that a part's diff touches only its own concern's files besides the executor and shared types, and the departure is forced by D12's guard landing in this part.
- **Tests cut, not moved.**
  Each card deletes the engine tests whose rule its core table holds and the rows that held one rule at several tiers, under the parent's added entry "The restructure cuts fabric's test code"; the change description lists each deleted test and, for each kept one, the rule it alone guards.
- **`handover.go`'s own trailer reader stays.**
  It belongs to the merge and landing concern, so card 1 leaves it; the core's `TrailerValue` is the rule the moved code uses.

## PATTERN changes

- `PATTERN-fabric-boundary` — changes: Changing fabric or running git on warp or weft: fabric is `fabricengine`, `fabriccore`, `fabriclayout` and `fabriccli`; only `fabricengine` runs git; all but `fabriccli` import nothing above fabric; fabric learns nothing of IDEs, shuttle, shed, the board or heddle. (test)
- `PATTERN-fabric-core` — adds: Deciding a fabric verb: rules only in `fabriccore`, from a phased snapshot to an action list, no git or I/O, tested at tier0; `fabricengine` reads and runs them under the verb's locks; fabric's tests import no module above fabric; seams speak fabric's vocabulary.

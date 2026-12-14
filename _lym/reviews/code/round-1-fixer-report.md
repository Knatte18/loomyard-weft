---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The stamp condition applies only to slugs origin's tip does not hold, in fabriccore.EndedHistoryFloor, not to every slug in the floor choice. The proposed form let one stampless slug the tip already decided lift the bound for all of them. localLedgerRuns also stamps a run the local commits created and removed, which would otherwise walk the whole history."
  - id: F3
    disposition: fixed-differently
    reason: "The floor is set in weftEndedCandidates, so it also reaches readWeftEnded, the read `lym fabric pull` runs; the proposed site, weftEndedByOrigin, serves only the push retry. No merge base is used: a head with no commit origin lacks is the floor, and otherwise the first parents of the board's own commits are read in one git run (gitrepo.Repo.FirstParentsNotIn) and judged by fabriccore.EndedWalkFloor."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "endedByOrigin's doc takes the proposed wording. endedWalkFloor's doc says `the board's own commits` without `the replay carries`, since the weft reads that now call into the floor choice replay no board commit."
---

# Round 1 fixer report

## Changes

- **F1:** the floor choice is `fabriccore.EndedWalkFloor`, with table rows in `TestEndedWalkFloor`; `endedWalkFloor` in the engine only reads first parents.
- **F2:** `fabriccore.EndedHistoryFloor` lifts the floor for a stampless slug absent at origin's tip; `readEndedHistoryPage` asks it for each page. `localLedgerRuns` takes a missing stamp from a local commit's ledger. Premise checked against `boardengine.FabricReplay.CommitRuns`, which claims a slug from a design-file or record path alone.
- **F3:** both weft reads pass a floor. The fix key left the stamps' coverage unverified: `weftEndedCandidates` stamps only slugs the board head's ledger holds, so `EndedHistoryFloor` covers the rest.
- **F5:** the set-aside row of `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection` puts 130 ledger commits above the ended run's line. The fix key asked for more than 64; only more than two pages catches a later page read without its extra commit. The table lets a row commit on origin before the local commit.
- **F6:** the two doc comments.
- The change description at `_lym/landing/summary.md` follows the new behaviour and passes `lym loom validate-description`.

Red checks, each through `lym gate test`, all breaks restored:

- `TestEndedWalkFloor`, floor rows: with the local-commit skip removed, the linear-chain and root rows failed; with the known start and the same-parent skip removed, the known-start and same-parent rows failed; with the second-parent case removed, the two-outside-parents row failed.
- `TestEndedWalkFloor`, `History_` rows: with the stamp condition inverted, all three failed.
- `TestFirstParentReads/FirstParentsOfARange`: with a root mapped to itself and a merge to its last parent, both assertions failed.
- The F5 row: with a later page's `limit+1` reduced to `limit`, the set-aside tag was missing.

`localLedgerRuns`' local-commit stamp has no test: the engine holds broad flow tests only, and the test ledger writes no created stamp.

## Self-check

- fix-code-correctness, MEDIUM, create-then-remove walks the whole history: fixed.
- fix-code-correctness, LOW, weft reads read every board commit's parents: fixed with one git run.
- fix-code-consistency, MEDIUM, summary's "never held" sentence: fixed.
- fix-code-consistency, LOW, `endedrun.go` header: fixed.
- fix-code-consistency, LOW, `endedrun_test.go` header: fixed.
- fix-proposal, MEDIUM, one stampless slug lifts the floor for all: fixed.
- fix-proposal, MEDIUM, unpushed remove loses the bound: fixed.
- fix-proposal, MEDIUM, per-commit reads after a squash on the weft paths: fixed.

fix-proposal also noted, outside its findings, that the F5 row runs with no floor, so a wrong weft floor would not fail it. No test was added for it.

## Disputed

## Deferred

## Rulings

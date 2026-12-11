---
dispositions:
  - id: F11
    disposition: fixed
---

# Round 2 fixer report

## What changed

F11, commit `c0df1439c`:

- `internal/gatecli/green.go`: `formattedCarries` sets only `Tree` and `Commit`, so a copy keeps the `RanOnTree` of the entry it copies.
  The comments on `greenEntry`, `RanOnTree`, `exactTreeOnly`, `openGreen`, `formattedCarries` and `carriesOverInert` match.
- `internal/gatecli/doc.go`: the Inert paths and Green record sections say Finalize's gate key takes a pass carried over formatting.
- `internal/gatecore/green.go` and `docs/dotnet-hub.md`: the same exception added to their exact-tree claims.
  The review did not name these two files.
- `internal/gatecli/green_test.go`: the subtest is renamed, its exact-tree assertion now expects the carried pass,
  and it adds the case of an inert carry that is then formatted.
- `_lym/landing/summary.md`: the Green carry and Tests bullets corrected; `lym loom validate-description` passed.
- The commit carries a `Loosened-Check` line for the changed `TestGreenRecord` assertion.

The fact the `fix` key left unverified: the changed assertions do fail with the code broken.

Red-checked with `lym gate test --tier 0 ./internal/gatecli -- -run '^TestGreenRecord$'`, in the formatted-carry subtest of `TestGreenRecord`:

- `RanOnTree` forced false in `formattedCarries`: failed on the carried entry's flag and on the exact-tree lookup returning nil.
- `RanOnTree` forced true: failed on the exact-tree lookup finding an entry for the formatted inert carry.

Both breaks were restored, and `git diff` was empty afterwards.

`lym gate test ./internal/gatecli ./internal/gatecore` passed at tier0 after the last edit; no higher tier was run.

## Self-check

Commit `a6dcfa9e1` holds the changes from these findings.

- fix-code-correctness and fix-code-consistency (merged), MEDIUM, "No landing gate" claimed more than the code holds: fixed.
- fix-proposal, LOW, the format carry stated no bound for tests that read source text: fixed.

## Disputed

## Deferred

## Rulings

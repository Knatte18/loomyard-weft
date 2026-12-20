---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Round 1 fixer report

## Changes

F1, F2, F4 and F5 are in `internal/heddlecli/cli_integration_test.go`, commit `ff1c96818`.

- **F1:** `RenderSeedsAndWritesThePrime` compares whole exclude lines instead of substrings.
  The unverified fact holds: the step before strips the root `/<path>` lines and checks that the refused renders leave the file unchanged.
- **F2:** `runFlow` logs each step's name before running it, and its doc comment says so.
- **F4:** corrected the comment above the `EntryOverrideAndImportVerbs` flow.
- **F5:** the comment above the `RendersAcrossWorktreesAndAnchors` flow now names its last step.
- **F3:** removed the same-machine sentence from `_lym/landing/summary.md`; `lym loom validate-description` passes.
  `lym gate report` confirms the premise: the after call ran on septim, and the baseline holds CPU figures from both neve and septim.

### Red check

`TestHeddleCLI/RendersAcrossWorktreesAndAnchors`, tier1: with `SeedWarpExclude` seeding under `backend` instead of the location's anchor,
`RenderSeedsAndWritesThePrime` failed with `exclude file lacks /CLAUDE.local.md`, `/AGENTS.override.md` and `/.heddle`.
The output also showed the step-name log lines of F2.
The break is restored and the tree is clean.

### Verification

- `lym gate test --guards ./internal/heddlecli` passed; it ran no test of the package itself in tier0.
- `lym gate test --tier tier1 ./internal/heddlecli` passed, running `TestHeddleCLI` and its three flows.
- `lym loom lint-comments` passed.

## Self-check

No fork reported a finding: `fix-code-correctness`, `fix-code-consistency` and `fix-proposal` all returned a report.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

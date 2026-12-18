---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Flags as proposed, with two changes. An anchored entry mapping also counts as shared, since another key that aliases the whole entry would gain comments through an append. A shared list that already holds comments is left without a flagged line, since the operator has nothing to do."
  - id: F3
    disposition: fixed
---

## Changes

All three findings share `internal/gateslot/reinterpret.go` and are in one commit, `1a9c1f1b8`.

- **F1:** added the `gateLintsLeaf` constant and built the notice's key with `keyName`.
  `configengine.KeyName` returns `module + "." + path` (`internal/configengine/config.go:106`),
  so the notice names `gate.gates.code-burler-fix.lints`.
- **F2** (fixed differently): a list lacking `comments` that is written through an alias or anchor, on the entry or on the list, is flagged and the file is unchanged.
  Added `resolveAlias` so the shared list is read before the decision.
- **F3:** a null `lints` value becomes a sequence holding `comments`.
- `TestAddCommentsLintToBurlerFix` gained the `ANullListGainsComments` and `AnAnchoredListAnotherKeyAliasesIsFlagged` rows and a `wantFlagged` field.
- `_lym/landing/summary.md` now describes the null and shared-list behaviour and names the key in full; `lym loom validate-description` passes.

Red check: with the module prefix stripped from the key, and the shared and null branches disabled, `TestAddCommentsLintToBurlerFix` failed in tier0.

- `ANullListGainsComments`: decoded lints were nil.
- `AnAnchoredListAnotherKeyAliasesIsFlagged`: the file was rewritten and nothing was flagged.
- `ATunedListGainsCommentsAndOtherKeysStay` and `AnEmptyListGainsComments`: the rewrote line named `gates.code-burler-fix.lints`.

`lym gate test --guards ./internal/gateslot` passed on the committed code, and `lym loom lint-comments` passed against `5ff455a1b`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: LOW, the change description did not say that a shared list is flagged or that a null value gains `comments`: fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings

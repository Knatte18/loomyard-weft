---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The pattern span changed as proposed. The proposed comment sentence, that an unquoted value passes, is false for --trailer, which opens a line with no quote, so the comment limits it to a value given to -m."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed claim, that a mid-sentence mention with no quote directly before it passes, is false after --trailer, which also matches inside a message. Both comments and the change description name --trailer beside the quote."
  - id: F4
    disposition: fixed
---

# Round 1 fixer report

## Changes

- `internal/shellguard/llmcredit.go`, `llmCreditLinePattern`: a JSON-encoded tab may stand between the colon and the name of a `Co-Authored-By` line.
  No test row was added, as F1 asks, so no test pins the tab spelling; no test changed, so none was red-checked.
- `internal/shellguard/llmcredit.go`, the comment inside `llmCreditRow`: it states the spellings and commit forms that pass,
  including a listed wrapper that takes a flag, and the quoted or `--trailer` mention that is falsely denied (F1, F2, F3).
- `internal/shellguard/llmcredit.go`, the comment of `llmCreditLinePattern`: the mid-sentence claim is bounded (F3).
- `_lym/landing/summary.md`: the design decision on mid-sentence mentions is bounded the same way; it passes the description validator.
- `internal/shellguard/amend.go`: the file header names the git commit matcher (F4).

`lym gate test --guards ./internal/shellguard` passed on the final code, and the comment lint passed against `eda5b4ba4`.

## Self-check

- fix-code-correctness, MEDIUM, "an unquoted value passes" is false for `--trailer`: fixed; the sentence names `-m`.
- fix-code-consistency, LOW, the same unquoted `--trailer` case: fixed with the finding above.
- fix-code-consistency, LOW, a mid-sentence mention after `--trailer` still matches: fixed in both comments and the change description.
- fix-proposal, MEDIUM, the same unquoted `--trailer` case: fixed with the finding above.
- fix-proposal, LOW, the same mid-sentence `--trailer` case: fixed with the finding above.
- fix-proposal, LOW, a listed wrapper that takes a flag also passes: fixed; the row's comment says so.

## Disputed

## Deferred

## Handed to the parent

## Rulings

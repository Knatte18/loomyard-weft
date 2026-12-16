---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1: `spentFixersCause` renders the failure without the log path and appends `Full log: <path>` last, when the report has a path.
  Its doc comment says so.
- F2: `finishRun` counts only the fixers that have a `Record`.
  The comment on `ran` and the count bullet in `_lym/landing/summary.md` say the same.
- F3: the first sentence of `RenderVerifyGateFailure`'s doc comment now names what the text omits, as two sentences to stay within the line limit.

F1 and F2 are one commit and F3 is another.
No test was added or changed, so none was red-checked.
`lym gate test --guards` passed for `./internal/weaverengine` and for `./internal/runplan`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (the summary's lost-fixer sentence is too broad): fixed, in `_lym/landing/summary.md`.
- fix-proposal, LOW (the same sentence, and the 3 and 4 example holds only when every fixer started): fixed, in the same edit.

## Disputed

## Deferred

## Rulings

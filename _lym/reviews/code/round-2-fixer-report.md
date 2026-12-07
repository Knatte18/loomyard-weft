---
dispositions:
  - id: F1
    disposition: fixed
---

## What changed

**F1: warning for a listed rename tool with no check.**

- `websterengine.RenameCheckNotice` (`internal/websterengine/renametooling.go`) returns the warning when a rename tool is listed, `language.rename_checks` is empty and a card holds a symbol pair. It refuses nothing.
- `begin-batch` puts it in the success envelope's `warnings`.
- `recover-batch` puts it in the `warnings` of every envelope built from the awaited recovery: running, terminal and batch-failed. The `rechecked` envelope starts no batch and carries none.
- Weaver's `runBatch` logs it with `logger.Warn` before the batch's first strand. `logger` writes it to stderr and to the durable trace file. The journal was not used, since its text goes into the implementer prompt.
- The template comment, the `languageconfig` package doc, `docs/python-hub.md`, `contracts/specs/loom-plan-spec.md` and `_lym/landing/summary.md` describe the warning. `lym loom validate-description` passed.

What the fix key left unverified:

- The two verbs find the requested batch's cards in the execution batches they already load, by the first card's number (`renameCheckWarnings`).
- `recover-batch`'s success envelopes already carried `warnings`.

No file with a length ratchet entry changed.

**Test:** `TestRenameCheckNotice` (tier 0). Red-checked by making the function always return empty: `ToolAndNoCheck` failed with `RenameCheckNotice() = ""`.
The envelope and Weaver call sites have no test of their own.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM (template and plan spec promise a warning without requiring a listed tool): fixed.
- fix-proposal, LOW (same template wording): fixed, merged with the finding above.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings

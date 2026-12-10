---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

F1 is a `decision`-class finding held by the parent, so this report leaves it out.

## Changes

- **F2** (`da36817d9`): `TestReplayer/NameAndClaims` now asserts `Claims(OrchPromptFileName)` at the root and no claim on `"sub/"+OrchPromptFileName`, and its error text names ORCH.md.
  The subtest stays parallel, and no orch role reader is installed.
  Red-checked: with `OrchPromptFileName` dropped from `Replayer.Claims`, the subtest failed at `replayer_test.go:82`.
- **F3** (`d7ae768b6`): `TestRenderOrchPrompt` no longer checks the `# Orch prompt` title.
  Its fourth ordered item now starts at the role's widened fence, so it no longer holds the role section's heading or sentence.
  The commit carries a `Loosened-Check` trailer for the dropped title check.
  Red-checked the unverified fact: with the role written before the entries in `orchPromptText`, the test failed at `orchprompt_test.go:64`, which reported the role fence ahead of the part above it.
- **F4** (`f944f99ff`): `saveLocked`'s doc comment now names the orch prompt file beside the overview.
  The comment is two sentences, because `lint-comments` refused both the one-line form, for its length, and a break at "lock, which".

Every break was restored, and `git diff` was empty afterwards.
The tier0 gate on `./internal/heddleengine` and `./internal/heddlecli` passed before the commits.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings; no set left unchecked.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

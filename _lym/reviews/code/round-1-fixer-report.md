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

Commit `1d0be42f4` holds the changes under `docs/research/`.
The edits to `_lym/landing/summary.md` are not committed.

- F1: the report's `commit` is `unknown`, and the sentence under the command now reads "The checkout's head was not recorded."
  The clause naming `main`'s tip is dropped:
  the time of the run, which the fix left unverified, is in none of the decision record, the support log or the round's focus file.
  The second design decision in the summary says the same.
- F2: the preamble outcome and the index outcome carry the proposed text, with the note's slug in backticks.
- F3: the report and the summary say "the user note `kwinplace-retile-trial`".
- F4: the summary names the parent's ruling and its entry in the decision record.
- F5: the index entry is first in the `reed` section; F2's text removed the host name from it.

No test was added or changed, so nothing was red-checked.

Verification: `lym gate test --tier 0 ./cmd/lym -- -run TestResearchPreamble` passed (20 passed, 0 failed, 0 skipped),
and `lym loom lint-comments` and `lym loom validate-description` both reported ok.

## Self-check

No fork reported a finding.

- `fix-code-correctness`: no findings.
- `fix-code-consistency`: no findings.
- `fix-proposal`: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

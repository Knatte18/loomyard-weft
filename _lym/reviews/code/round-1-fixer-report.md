---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed edits are made, with these differences: the section 3 closing sentence names the two domains, the table cell limits its yes to the grant, the line saying the -E command reaches the server's socket through the grant drops \"through the grant\", and the -E domain is listed as an open question in the report and the summary."
  - id: F2
    disposition: fixed-differently
    reason: "The proposed row put a fact about open(O_PATH) in the assumption column and answered it yes. The row keeps the design's assumption (D3), marks it unmeasured with the ENOENT fact and the missing builder run, and the report and summary list it as an open question."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed here= line searches an exported CDPATH for the documented relative path, and a hit prints the directory into here. The line is CDPATH= cd -- instead of a bare cd."
  - id: F6
    disposition: fixed-differently
    reason: "The proposed sentence left out the grants on Claude Code's launcher and release directory, which runDomain in toolchain/main.go also adds for every command. The sentence names them."
  - id: F7
    disposition: fixed
  - id: NIT1
    disposition: fixed
---

# Code review round 1: fixer report

## Changes

- F1, F2, F3, F4, F6, F7 (commit `afe40a0bf`): `docs/research/platform/landlock-trials-2026-12.md` states what the trials measured.
  F1, F3 and F4 also edit `_lym/landing/summary.md`.
- F5 (commit `10373ca23`): `run.sh` finds the repository from its own directory.
- NIT1 (commit `5014ff529`): the index link in `docs/research/README.md` points at the trials' directory.
- Self-check (commit `d6b13cc84`): the report's missing-path row, `-E` sentence, `-E` table cell and open questions; the summary's open questions.
- Self-check (commit `9879cffab`): `CDPATH` is cleared for `run.sh`'s directory lookup.
- Self-check (commit `9755015b5`): the header comment of `failure-modes/main.go` says which bits the program tries.

No test was added or changed, so nothing was red-checked.
`sh -n` on `run.sh`, `go vet` on `failure-modes/main.go`, `lym loom validate-description` and `lym loom lint-comments` passed.
`run.sh` itself was not run, and no trial was run again.

## Self-check

- fix-code-correctness, LOW, `CDPATH` corrupts `here` in `run.sh`: fixed.
- fix-consistency, LOW, the `-E` table cell answers yes for the whole row: fixed-differently, the yes is limited to the grant and the cell keeps "its domain unmeasured".
- fix-consistency, LOW, the `failure-modes` header claims the whole range of bits: fixed.
- fix-proposal, LOW, "which of the two domains" has no antecedent: fixed.
- fix-proposal, LOW, the missing-path row answers yes to a fact the design does not state: fixed.
- fix-proposal, LOW, `CDPATH` corrupts `here`: fixed, merged with the fix-code-correctness finding.
- fix-affected-set, LOW, the `failure-modes` header twin of F7: fixed, merged with the fix-consistency finding.

## Disputed

## Deferred

## Rulings

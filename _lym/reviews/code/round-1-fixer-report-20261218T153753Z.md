---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed wording gave `lym loom decision replace <slug>` without --by, which the verb refuses; the role file now passes --by parent and points at each verb's --help for the other flags."
---

# Fixer report, code review round 1

## Changes

- **F1.** The `answererMaySettle` doc comment, the `relayengine` package doc, `docs/overview.md`, `contracts/orchrole/role-raddle-split.md` and `_lym/landing/summary.md` now say that the split's approval and a record change are most of what a raddle agent asks, not all of it.
  The role file says how to answer any other question, and the summary states that such a question also skips the answerer.
  The role-keyed route is unchanged.
- **F2.** The role file's second ask now covers a missing decision, a changing decision and a cut-short or superseded bullet, and names `lym loom decision add` and `replace`.
  The unverified point holds: `decision add` is accepted on a raddle run at Raddle-Write, since the raddle recipe commits the record in its `Record-Write` row and the run has no Code-Review round.

No test was added or changed, so there was nothing to red-check.

Commits: `7b5f31f56` (F1, F2, one group since both change the role file) and `02381753e` (the self-check's fix).
`_lym/landing/summary.md` is in neither commit; `lym loom validate-description` passes on it.

Gate: `lym gate test --guards` passed over `./internal/relayengine ./contracts/orchrole` for the first commit and over `./contracts/orchrole` for the second.
The second run reports that `contracts/orchrole` holds no tier0 test.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: LOW, `replace` named without `--by`: fixed with my own change (`--by parent` plus a pointer to `--help`).
- fix-proposal: LOW, the same defect, also naming `--from` and `--base-sha256`: merged with the one above; the `--help` pointer covers those flags.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

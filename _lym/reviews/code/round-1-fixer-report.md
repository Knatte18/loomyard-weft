---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The rule moved into one method, pushledger.Entry.OwedSince, which both the sync field and the dobby summary call, instead of a second copy of it in dobbyengine's owedSince; two copies of the rule are what drifted apart."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 (commit `1a0957552`): added `Entry.OwedSince` in `internal/pushledger/ledger.go`, the earlier of the first-owed time and the oldest landing.
  `SyncStatus` and `summarisePushes` call it, and `owedSince` in `internal/dobbyengine/pushsummary.go` is deleted.
  Marked fixed differently: the proposed rewrite of `owedSince` was not made, for the reason in the frontmatter.
  `_lym/landing/summary.md` now says both read that date.
- F2 (`_lym/landing/summary.md`, not committed): `**Door:** one-way` and `**Blast radius:** pushes`, with no prose on either line.
  The reason for the one-way door is stated in the section on the removed clear time.
- F3 (commit `2bcdf9b12`): the `PushLedgerDirName` doc names the hub's last milestone instead of the clear time.

No test was added or changed, so none was red-checked.
The `TestSyncStatus` row for a landing older than its `FirstOwed` covers the rule `Entry.OwedSince` holds.

`lym gate test ./internal/pushledger ./internal/dobbyengine ./internal/lymdirs` passed (tier0, no failures).
`lym loom lint-comments` and `lym loom validate-description` report ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW (the description's sentence on the stale time does not say the staleness ends): fixed.
  The sentence now says the field can be stale until that binary writes the file again.

## Disputed

## Deferred

## Rulings

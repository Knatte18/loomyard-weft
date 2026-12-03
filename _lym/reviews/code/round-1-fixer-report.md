---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed wording says the usage lines name the account, but `AccountUsageLines` renders them without the name and nothing reads `HubAccount.Name`. The unread field and its one assignment in `hubAccountOf` are deleted instead."
  - id: F4
    disposition: fixed
---

## Changes

- F1, `docs/reference/claude-accounts.md`, `## What the views show`: removed the account rows from the README bullet.
  The next bullet states the accounts block of a beam's window and `lym beam status` directly, and says the board README shows none of it.
  Beyond the proposed text, it keeps the conditions of the warning rows and adds the retired pacing target, as `AccountOverview` warns.
  Commit `b62e645dc`.
- F2, `docs/overview.md`: replaced the account row lines with the statement that the farm row reads on or off
  and that the table holds no farm address and no account usage.
  Commit `68ce8e50c`.
- F3: commit `a97b15ea7` applied the proposed doc wording.
  The self-check showed it false, so commit `11634f618` deletes `HubAccount.Name` and its assignment in `internal/battencli/overviewaccounts.go`.
- F4, `_lym/landing/summary.md` (not committed): split the design decision bullet as proposed.
  After the self-check, the intro and the parent bullet name what was dropped instead of claiming that nothing machine-specific remains,
  and the deletion bullet records the removed `Name` field.
  `lym loom validate-description` passes.

No test was added or changed.
`lym gate test ./internal/boardengine ./internal/battencli` passed after the last code change, with 0 failed and 59 skipped.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, MEDIUM, the F3 doc wording names the account in usage lines that never name it:
  fixed as proposed, by its alternative of deleting the unread field and its assignment.
- fix-consistency, LOW, the change description still claimed that nothing describing one machine's setup remains:
  fixed as proposed.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings

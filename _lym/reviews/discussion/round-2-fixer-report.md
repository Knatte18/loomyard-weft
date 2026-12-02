---
dispositions:
  - id: F27
    disposition: fixed-differently
    reason: "The proposal names the unset-list candidates as every registered number, each by its positional letter. That ignores D3's map, which can send a letter to another number: with claude.account_numbers mapping A to 3, number 1 would be named A while A resolves to 3, and a number above 26 has no positional letter. D3 instead defines the hub's letters with no list set as every letter from A to Z whose number, through the map, the registry holds. D9 and D12 name that case. The rest of the proposal is applied as written."
  - id: F28
    disposition: fixed
---

# Round 2 fixer-report — discussion

## Changes

- **F27** (fixed differently; the reason is in the frontmatter). Both premises hold against the code.
  `boardengine.RewriteRunSettings` skips an entry whose `run_settings` is empty (`internal/boardengine/runsettings.go:42`), and `task.Account` is a separate field.
  `walkHub` commits the hub-wide step before `reconcileWorktree` commits a worktree's beam.yaml (`internal/hubreconcile/walk.go:145-157`).
  Changes to `_lym/discussion/decision-record.md`:
  - D3: claude.account_letters is unset by default. While it is unset, no letter is refused as unlisted, and the hub's letters are every letter from A to Z whose number, through the map, the registry holds.
  - D3 rationale: a sentence on why the list stays unset.
  - D9 and D12: each names the unset-list case beside "the hub's letters".
  - D1: the walk's list update applies only when the hub sets the list, and is committed in the hub-wide step before any rename. A rename whose letter is still unlisted waits for a later walk. The extended step visits every entry holding an `account` value, whether or not it has `run_settings`, citing `boardengine.RewriteRunSettings`.
  - Criteria: the tier0 D1/D3 row adds the unset-list `auto` case. The tier1 walk row adds the commit order, the held rename and the account-only entry.
- **F28** (fixed). The `## Open risks` bullet on config-version-skew is deleted, with no replacement. Both added entries are untouched.
- **Self-check fixes**:
  - D3 gains a refusal: setting the list is refused while the list lacks a letter that a board entry's `account` field or the prime's or a beam's beam.yaml names, and the refusal names each such place. The tier0 row pins the board-entry case.
  - The tier0 row's unlisted-letter refusal is scoped to a hub that sets the list.
  - In `_lym/discussion/support-log.md`, the Q3 ledger line reads "unset by default", and the board-scope 5 line records the round-2 settlement.

No test changed, so there was nothing to red-check. This target is a decision record, which has no gate.

## Self-check

Every fork returned a report. None created a throwaway repository.

- fix-consistency, LOW, tier0 row's unlisted-letter refusal has no list to test against: fixed.
- fix-consistency, LOW, support-log Q3 says default `[A]` and board-scope 5 says "named in Open risks": fixed. I added to each line instead of rewriting the logged history.
- fix-proposal, MEDIUM, a hub that first sets its list refuses the letters the walk wrote while no list was set: fixed, by D3's refusal of a list lacking a letter in use. fix-way-forward's LOW on the same gap is merged into this one.
- fix-claims: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

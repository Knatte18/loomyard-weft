---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed cap used every other window with a reading ahead of now. The change made caps a window only by a read window that resets no sooner, so a short window never limits a longer one that renews later; the seven-day window still caps the five-hour one, as the review intends."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The proposed update named only the account2 line of the first ShowAccounts case. Account1 in that case also has no headroom, so its expected line now reads passed over too."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

F3 is a `decision`-class finding and went to the parent, so this report leaves it out.

## Changes

Each group is one commit.

- `claudeengine: fix F1, F2, F5, F6, F10, F12, F15` (`accountmigrate.go`, `accountmigrate_test.go`, `doc.go`, `docs/reference/claude-accounts.md`):
  - F1: the warning builds the key through `keyName(retiredAccountsKey)` and no longer claims the list reads as absent.
  - F2: `migrateRetiredAccounts` reads the machine layer through `configengine.Layers` (`readMachineAccountKeys`), once before the lock to skip the common case and once under it. `LayerFile` only forms the lock path.
  - F5: it returns nil when the engine is told no account directory, and `seedMigratedUsage` lost its empty-directory branch. The doc comment, `doc.go` and the reference doc say the migration needs an account directory.
  - F6: it seeds every migrated number first, then runs `Set`, then `Unset`.
  - F10: the info line names each removed key from `retired` and the pins sentence appears only when the pins were removed.
  - F12: `numberedRetiredAccounts` logs an entry that does not decode, with its line and error.
  - F15: `retiredList` carries `seven_day: 0` and a second entry naming account 2, and the first case expects only `five_hour: 80`. A new row, `AnEngineToldNoAccountDirectoryLeavesTheFileAsItIs`, covers F5.
- `claudeengine: fix F4, F14` (`accountpick.go`, `accountpick_test.go`): `expiringQuota` caps a window's headroom as described under the dispositions. A new `TestPickAccount` row, `ALongerWindowNearlyUsedCapsAFreshShorterWindow`, covers it. `TestExpiringQuota_Text` is deleted.
- `claudeengine: fix F8, F11` (`accountverbs.go`, `accountverbs_test.go`): `ShowAccounts` prints `passed over` for an account without headroom, and the doc comments name the migration write and the `passed over` text.
- `claudecli: fix F7` (`cli.go`): the `account show` help names the fastest-expiring window, the last line and the migration.
- `docs: fix F9` (`docs/overview.md`): the Settings paragraph names the farm, account rows, next-account row and warning row.
- `claudeengine: fix F13` (`accountstore_test.go`): a `TestMergeUsage` row pins a same-reset reading that moves `ReadAt` forward.
- `claudeengine: fix self-check findings`: see the self-check below.
- Gate repair: the comments the round added in `accountmigrate.go`, `accountmigrate_test.go`, `accountpick.go`, `accountverbs.go` and `doc.go` were rebroken one sentence per line, and the over-long lines were split at a sentence boundary. No code changed.

## Red-checks

The runs used `lym gate test ./internal/shuttleengine/claudeengine -- -run '<tests>'` with the code broken, and the gate's report showed each test run and fail.

- `TestPickAccount/ALongerWindowNearlyUsedCapsAFreshShorterWindow`: the cap replaced by a no-op failed with `pickAccount() = account 1, true; want account 2, true`.
- `TestMergeUsage/TheSameResetWithALowerPercentageStillMovesReadAtForward`: the `ReadAt` case replaced by `false` failed.
- `TestClaude_MigratesTheRetiredAccounts/ANumberedDirectoryRegistersItsNumberWithItsWindowsAndUsage`: the threshold range filter removed made the registration invalid and the test fail.
- `TestClaude_MigratesTheRetiredAccounts/AnEngineToldNoAccountDirectoryLeavesTheFileAsItIs`: the early return removed failed with `registered accounts = map[2:...]; want map[]`.
- `TestClaude_ShowAccounts/ItNamesTheRowTheSettingAndEachRegisteredAccount`: the `passed over` text removed failed on the account lines.
- The first-wins rule of F15 was not broken separately: the first case expects `five_hour: 80` from the first entry, so a last-wins change would fail it, but I did not run that break.
- `TestClaude_ShowAccounts/AnAccountWithEveryWindowUsedIsTakenWithNothingToDiscard`, added after the self-check, was not red-checked: it pins an existing string in `text()`, and I broke nothing to see it fail.

Every break was restored, and `git status` showed a clean tree before the self-check.

## Disputed

No review finding is disputed.
Two fork findings of the self-check are, and the self-check section gives their grounds.

## Deferred

None.

## Rulings

None.

## Self-check

- fix-code-correctness, LOW: the `migrateRetiredAccounts` doc comment promised a retry after any failed step, though a failed `Unset` is not retried. Fixed as proposed: it now names a failed seed or registration.
- fix-consistency, MEDIUM: `docs/reference/claude-accounts.md` described the pace per window with no cap. Fixed as proposed.
- fix-consistency, LOW: the `quotaExpiry.headroom` field comment was stale. Fixed as proposed.
- fix-consistency, LOW: `doc.go` and the reference doc said both retired keys are removed. Fixed as proposed: the pins go only when the file held them.
- fix-consistency, LOW: the `account show` help and the reference doc did not mention `passed over`. Fixed as proposed.
- fix-consistency, LOW: the doc comment of `TestClaude_MigratesTheRetiredAccounts` lacked the new cases. Fixed as proposed.
- fix-proposal, LOW (F5): a board command that checks a number with no account directory is refused until an account verb migrates the list. Disputed, premise false: the refusal already names the `lym config claude --layer machine --set` way forward (`accountverbs.go:73`). The migration then waits for a caller that can also seed, which F5 asked for. No change.
- fix-proposal, LOW (F14): after F11, nothing pinned the `no headroom expires unused` text. Fixed with my own change: a `TestClaude_ShowAccounts` subtest pins the last line for an account whose windows are all used.
- fix-proposal, LOW (F12): an undecodable entry with no migratable one logs on every call. Disputed, every fix worse: the log is what F12 asks for, and a quieter log would hide the entry the operator must repair. No change.
- fix-affected-set: no findings.

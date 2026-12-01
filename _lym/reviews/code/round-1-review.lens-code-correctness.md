```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- `migrateRetiredAccounts`
  - No machine layer (no Anchor) returns nil: correct.
  - Absent file returns nil: correct.
  - `accounts: []` and `accounts: null` both return nil: correct.
  - `registered_accounts: {}` (empty) migrates, as the Goal asks: correct.
  - A second process waits on the lock, re-reads, sees registered accounts and does nothing, so it is idempotent: correct.
  - `configengine.Set` fails: nothing is removed, and that is correct. The log then says the list "did not migrate", which is true.
  - `configengine.Unset` fails after `Set` succeeded: the accounts are registered, but the log says "did not migrate, so it reads as absent". Wrong (F3).
  - `seedMigratedUsage` fails after the keys were unset: the seed is lost for good, and the log is wrong. Wrong (F2).
  - `account_pins` absent: the info line still says it "is removed". Wrong (F4).
- `numberedRetiredAccounts`
  - `~/.claude-account2` gives 2: correct.
  - `~/.claude-account02` is skipped: correct.
  - `~` alone, a relative `.claude-account2` and an absolute path with a trailing slash are all handled: correct.
  - A missing weight is 0, which retired the account under the old rules (b5ea224b8 `accountconfig.go:40-48`), so it registers nothing: correct.
  - An entry that does not decode (such as a non-integer threshold) is dropped with no log. If another entry migrates, it is lost with the list: LOW (F6).
  - A duplicate number keeps the first entry: correct.
- `registrationValue`: nil windows give `{}`; a threshold of 0 or 101 is dropped; known windows come out in order. Correct.
- `seedMigratedUsage`
  - Empty name, a name equal to the number, `default` and a missing record each write nothing: correct.
  - A record with windows plus a block seeds both: correct.
  - An engine told no `AccountDir` writes nothing, yet the migration still removes the list, so the seed is lost for good (F1).
- `loadAccountConfig`: if the migration fails, the load still goes on. Correct, apart from the misleading message (F3).
- `heldRetiredAccountKeys`: an absent machine file gives nil; an empty document gives nil. Correct.
- `retiredKeysHeld`: correct.
- `retiredAccountKeysText`: correct.
- `expiringQuota`
  - Empty usage: both windows are fresh and five_hour wins at 20/h. Correct.
  - A reading at or above its threshold has headroom 0 and gives the zero value. Correct.
  - A reset in the past, or `ResetsAt` 0, counts as fresh. Correct.
  - A reset 30 s ahead is clamped to one minute, so there is no division by zero. Correct.
  - A window the account never reported is skipped when other readings exist. Correct.
  - seven_day at 98 % used with no threshold, plus a fresh five_hour: it ranks at 20/h, though only 2 points can be spent before the weekly window caps it. Wrong (F0).
- `quotaExpiry.rate`, `.text` and `durationText`: 30 min gives `0h30m`; 5 h gives `5h00m`; the zero value gives "no headroom expires unused". Correct.
- `soonestExpiring`: a tie keeps the earlier, lower-numbered account. Correct.
- `nextAutoPick`
  - No login: false with its reason. Correct.
  - An account with headroom: the reason is its expiry text. Correct.
  - The fallback branch gives the passed-over reason. Correct.
- `ShowAccounts`
  - A blocked account prints "no headroom, five_hour: 100% headroom, a fresh window…" because `expiringQuota` ignores `BlockedUntil`. The output contradicts itself (F5).
  - The no-account path gives no next line. Correct.
- `AccountOverview`
  - No accounts: warning only. Correct.
  - Accounts, none logged in: `Next` is empty with its reason. Correct.
  - `AccountDir` empty: every window reads as unread. That is not reachable from hubgeom, which passes `AccountDir`. Correct.
  - A retired key present adds a warning. Correct.
  - It never migrates. Correct.
- `mergeUsage`, new branch
  - Same reset, equal or lower percentage, later `ReadAt`: `ReadAt` moves forward. Correct.
  - Same reset, stored `ReadAt` newer: unchanged. Correct.
- `parseStatusLine`: stamps `ReadAt` with now. Correct.
- `readHubSettings` and `farmText`
  - Gate config fails to read: slots and farm are both marked unread. Correct.
  - Farm off, on with no listener, and on with a listener each give their text. Correct.
- `readAccounts`: no keeper gives empty; an overview error gives unread; the field-by-field conversion of the windows matches. Correct.
- `hubSettingsTable`, `defaultProfilesText`, `accountRows`, `accountUsageText`
  - Unread, empty and populated cases all render as described.
  - A zero `ReadAt` omits the age.
  - The trailing blank line keeps the old section shape.
  - Correct.

**Findings**

- **F0. MEDIUM, design.** `internal/shuttleengine/claudeengine/accountpick.go`, `expiringQuota` (diff 009, lines 506-527).
  - Each window's pace is judged on its own, so a fresh five-hour window counts 100 % headroom even when the seven-day window has almost none left.
  - Example: seven_day at 98 % used with no threshold (registered `{}` is the common case) ranks at 20 %/h. It beats an account at 50 % five-hour headroom resetting in 3 h (16.7 %/h), yet only 2 points of its five-hour headroom can be spent before the weekly window stops it.
  - That breaks the Goal's "quota that would otherwise go unused". The fix: cap a shorter window's headroom by every longer window's remaining headroom before taking the pace.
- **F1. MEDIUM, design.** `accountmigrate.go`, `seedMigratedUsage` and `migrateRetiredAccounts` (diff 009, lines 218-235 and 290-294).
  - An engine told no account directory still migrates and removes the retired list, but skips the seed, so the old usage can never be seeded again.
  - Such a caller exists on a real path: `internal/boardcli/cli.go:98` builds the keeper with `shuttleengine.Worktree{}` and calls `CheckAccountNumber`, which now calls `loadAccountConfig`.
  - This undoes the Goal's "Seed each account's usage on registration". The fix: do nothing when `c.worktree.AccountDir` is empty, and leave the migration to a caller that knows the directory.
- **F2. MEDIUM, design.** `accountmigrate.go`, `migrateRetiredAccounts` (diff 009, lines 218-235).
  - The seed runs after `configengine.Unset` has removed the retired keys. A failed seed (such as a usage-file read error) returns an error, and the next run skips the migration because accounts are now registered. The seed is lost for good.
  - The fix: seed before `Set` and `Unset`, or treat a seed failure as non-fatal only after the writes.
- **F3. LOW, design.** `accountmigrate.go`, `loadAccountConfig` (diff 009, lines 159-163), together with the error returns after `Set` (lines 225-234).
  - Any error from `migrateRetiredAccounts` is logged as "the retired claude.accounts list did not migrate, so it reads as absent". That is false once `Set` has registered the accounts and only `Unset` or the seed failed: the registrations are in force.
  - The fix: word the log after the step that failed, or return a typed error that names what landed.
- **F4. LOW, design.** `accountmigrate.go`, the info log (diff 009, lines 236-238).
  - It always says "the retired claude.account_pins is removed, so the prime and each beam set beam.account instead", even when the file held no `account_pins` (`retired` holds only `accounts`). It never says `claude.accounts` was removed.
  - The fix: name the keys in `retired`.
- **F5. LOW, design.** `accountverbs.go`, `ShowAccounts` (diff 010, lines 44-47), as pinned by `accountverbs_test.go`.
  - A blocked account prints "no headroom, five_hour: 100% headroom, a fresh window of 5h00m, 20.0%/h": `expiringQuota` ignores `BlockedUntil` and thresholds already reached, so the line contradicts itself.
  - The fix: print the expiry only for an account with headroom, or "blocked" otherwise.
- **F6. LOW, design.** `accountmigrate.go`, `numberedRetiredAccounts` (diff 009, lines 249-252).
  - An entry that fails to decode is skipped with no log. When another entry migrates, the list is removed and the undecodable entry vanishes without trace.
  - The fix: log a warning naming the skipped entry.

**Tool calls**

1. `accountstore.go` lines 125-170 and `lock.AcquireWriteLock`: my context lacked `writeUsage` and `recordBlocked`, and whether the lock blocks or refuses a tracked path.
2. The retired config at b5ea224b8 (`template.yaml` and `accountconfig.go`): I needed the old meaning of an absent or zero weight.

I created no throwaway repository.

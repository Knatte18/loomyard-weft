---
verdict: BLOCKING
findings:
  - id: F1
    carries: F3
    severity: BLOCKING
    class: design
    location: internal/shuttleengine/claudeengine/accountmigrate.go#migrateRetiredAccounts
    summary: "The migration rewrites claude.accounts into claude.registered_accounts outside hubreconcile, against the headline rule of PATTERN-config-layers (a key move ships a move table, run by hubreconcile). No commit of the range carries a Pattern-Departure trailer, so the departure stays unrecorded."
    fix: "Keep the code as it is and add one commit to the range whose message carries the trailer line `Pattern-Departure: PATTERN-config-layers — the retired claude.accounts list lives in the machine layer, which the entry's own Machine layer rule bars every reconcile, hubreconcile.Ensure included, from reading, rewriting or removing, and turning a weighted list into a map keyed by account number is neither a move table nor a hub-base reinterpretation, so claudeengine migrates it where the accounts are loaded.` An empty commit (git commit --allow-empty) with a subject such as `claudeengine: record the migration's departure from PATTERN-config-layers` is enough; the trailer format matches the repository's earlier Pattern-Departure trailers. The other choice, moving the migration into hubreconcile, is not open: the entry's Machine layer section forbids it."
prior:
  - id: F1
    status: resolved
    answer: loadAccountConfig's warning now builds the key name with keyName(retiredAccountsKey).
  - id: F2
    status: resolved
    answer: readMachineAccountKeys reads the machine doc through configengine.Layers, and migrateRetiredAccounts reads it again after taking the lock before it decides.
  - id: F3
    status: open
    answer: The range still carries no Pattern-Departure trailer; carried as F1.
  - id: F4
    status: resolved
    answer: "The headroom cap now applies only from a read window that resets no sooner. That is sound: a window that resets first frees its headroom again before the longer window's reset, so it does not limit what the longer window can spend. The row ALongerWindowNearlyUsedCapsAFreshShorterWindow pins the case, and without the cap it picks account 1 (20%/h against 16.7%/h)."
  - id: F5
    status: resolved
    answer: migrateRetiredAccounts returns at once when the engine has no AccountDir, so the boardcli keeper built with an empty Worktree migrates nothing and discards nothing. The doc.go and reference doc say so.
  - id: F6
    status: resolved
    answer: "Seed, Set and Unset now run in that order. A failed seed leaves the file untouched, and writeUsage merges through mergeUsage, so a retried seed reaches the same record. A failed Set leaves the file as it was. A failed Unset leaves the registrations plus the retired keys, which LoadConfig's warning reports with its --unset way forward. The warning line claims only that the step named by the error did not land."
  - id: F7
    status: resolved
    answer: "The help now names the expiring window, the last line and the migration. Its closing clause, \"and registers no account itself\", reads as if show registers nothing, where the record meant the machine file. That is LOW wording, below this incremental round's bar for a new finding."
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
    answer: "The test is gone. _lym/landing/summary.md's Tests section still says TestExpiringQuota_Text pins the reason text. That is a LOW change-description claim outside the changed files, so it gets no new finding this round. The summary's next writer should drop the sentence."
  - id: F15
    status: resolved
---

### [BLOCKING] The migration's departure from PATTERN-config-layers is not recorded

**Location:** `internal/shuttleengine/claudeengine/accountmigrate.go#migrateRetiredAccounts`

**Issue:** `git log 0cd956d94..HEAD` shows no `Pattern-Departure:` trailer on any commit of the range.
PATTERN-config-layers' headline says a key move ships a move table run by `hubreconcile`.
The migration moves the retired `claude.accounts` into `claude.registered_accounts` from claudeengine's load path instead.
The parent ruled F3 in scope as fixer work.
Of F3's two choices, the reconcile route is closed: the same entry's Machine layer section says no reconcile, `hubreconcile.Ensure` included, reads, rewrites or removes the machine file.
That is the reason the entry itself forbids, so a trailer naming it records the departure, and the code stays as it is.
The change description's design-decisions section already gives this reason, but a description is no trailer.

## Focus verdicts

- **configengine reads, lock order and key names in accountmigrate.go.**
  Every read of the machine layer goes through `configengine.Layers`, both the cheap check before the lock and the decisive re-read under it.
  The writes go through `configengine.Set` and `configengine.Unset`.
  Every key name in a log line comes from `keyName` or `accountSettingKeyName`, which is `configengine.KeyName` over named constants.
  `AccountOverview`'s way-forward command passes the module-relative `registered_accounts.<n>` that `lym config claude --set` takes, next to the full name from `keyName`, as `retiredAccountKeysText` already did.
  The lock sits beside the never-tracked `.lym/config/claude.machine.yaml`.
  PATTERN-lym-files moves only a tracked file's lock under `.lym/locks/`, and `lock.refuseTrackedTree` exempts paths under `.lym`.
  Not a defect.
- **Step order and retries.**
  See prior F6: each failure point leaves a state that the next run either retries to the same result or reports with a way forward.
  The info line names only the keys actually removed, and it adds the `beam.account` sentence only when the pins were held.
- **Engine without an AccountDir.**
  The early return means no migration runs, so no usage is discarded.
  Not a defect.
- **Pattern-Departure trailer.**
  Absent; raised as F1.
- **expiringQuota cap.**
  A window's headroom is capped only by a read window that resets no sooner.
  One window can therefore rank past another's remaining headroom only when that other window resets first and frees its headroom again, which is sound.
  `ALongerWindowNearlyUsedCapsAFreshShorterWindow` pins the capped case, and it fails without the cap.
- **Help text and docs.**
  `accountShowCmd`'s Long, the `ShowAccounts` doc comment and `docs/overview.md`'s Settings paragraph match what the verb prints and writes.
  The one wording slip in the help's last clause is noted under prior F7.

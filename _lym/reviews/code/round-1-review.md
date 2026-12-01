---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/accountmigrate.go:40
    summary: "loadAccountConfig's warning names the key as the literal `claude.accounts`, against PATTERN-config-key-names, which asks for configengine's key-name helper over a named constant."
    fix: "In loadAccountConfig (accountmigrate.go, package claudeengine), build the warning with the package's existing keyName helper: logger.Warn(\"claudeengine: the retired \"+keyName(retiredAccountsKey)+\" list did not migrate fully; the step the error names did not land\", \"error\", err). keyName and retiredAccountsKey are both declared in package claudeengine (accountconfig.go). F6 rewords this same line; make both changes in one edit."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/accountmigrate.go:68
    summary: "migrateRetiredAccounts reads the machine layer file itself with os.ReadFile and yaml.Unmarshal; PATTERN-config-layers lets only configengine read a module's layer files."
    fix: "Replace the os.Stat and os.ReadFile reads of path in migrateRetiredAccounts with configengine.Layers(c.dirs, ConfigSpec()), and take the LayerDoc whose Layer is configengine.LayerMachine, as heldRetiredAccountKeys in accountconfig.go does. Unmarshal that doc's Bytes into the same keys struct, and return nil when no machine doc is present. Keep configengine.LayerFile only to form the lock path, and call Layers after the lock is taken so the decision reads the file under the lock."
  - id: F3
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/accountmigrate.go#migrateRetiredAccounts
    summary: "The migration moves the retired claude.accounts into claude.registered_accounts and removes both keys from an engine's load path. PATTERN-config-layers sends a key move through a move table and a meaning change through a reinterpretation, both run by hubreconcile, and no commit carries a Pattern-Departure trailer."
    fix: "Two choices. (a) Move the migration into the reconcile path PATTERN-config-layers names. This is unverified: the summary says no reconcile reads or rewrites the machine layer, and a move table renames a key rather than turning a list into a keyed map, so this choice may need new reconcile support. (b) Keep the migration in claudeengine and add a commit to the range with a `Pattern-Departure: PATTERN-config-layers` trailer that names why. The reason would be that no reconcile reaches the machine layer, and that the list-to-map rewrite is neither a move table nor a hub-base reinterpretation."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountpick.go#expiringQuota
    summary: "Each window's pace is judged alone, so a fresh five-hour window counts its full headroom even when the seven-day window has almost none left. An account at 98% of its unthresholded seven-day window ranks at 20%/h and wins, though only 2 points can be spent."
    fix: "In expiringQuota, compute each window's remaining headroom first. Then cap a window's headroom at the smallest headroom of any other window whose reading is ahead of now (the seven-day window caps the five-hour one) before dividing by the time to its reset. Add a TestPickAccount row: account 1 with seven_day 98% used resetting in 6 days and no five_hour reading past its reset, account 2 with five_hour 50% used resetting in 3h. Expect account 2."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountmigrate.go#migrateRetiredAccounts
    summary: "An engine told no account directory still migrates and removes the retired list but skips the seed, so the old usage is lost for good. boardcli/cli.go:98 builds such a keeper and calls CheckAccountNumber, which now migrates."
    fix: "At the top of migrateRetiredAccounts, return nil when c.worktree.AccountDir is empty, so the migration waits for a caller that can also seed. Drop the empty-dir branch of seedMigratedUsage. Change the doc comment line 'This happens only when the engine is told an account directory' to say the whole migration runs only then. Make the same change in the claudeengine doc.go paragraph and in docs/reference/claude-accounts.md's 'Retired account keys' section."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountmigrate.go#migrateRetiredAccounts
    summary: "The seed runs after configengine.Unset has removed the retired keys. A failed seed is lost for good, since the next run sees registered accounts and skips. loadAccountConfig then logs that the list did not migrate, though Set already registered the accounts."
    fix: "Reorder migrateRetiredAccounts: seed every migrated number with seedMigratedUsage first, then configengine.Set, then configengine.Unset. A seed failure then leaves the file untouched for the next run to retry, and a repeat seed merges to the same record. Keep each error naming its step, as the wraps already do, and word loadAccountConfig's warning so it does not claim the list reads as absent (folded into F1's edit of that line)."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/claudecli/cli.go:144
    summary: "The `lym claude account show` help still promises 'its quota use' and 'It writes nothing'. It omits the closing line naming the account a new auto worktree gets and why. The verb now prints each account's fastest-expiring window and that line, and it may migrate the machine file."
    fix: "Rewrite accountShowCmd's Long in internal/claudecli/cli.go. List 'its directory, whether it has headroom, the window whose headroom a reset would discard fastest, the time a usage limit blocks it until, and each stored usage window with its percentage, threshold and reset time'. Add that its last line names the account a new auto worktree would take now, and why. Replace 'It writes nothing.' with a sentence saying it first migrates a machine file that still holds the retired claude.accounts list and registers no account."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/accountverbs.go:78
    summary: "ShowAccounts' doc comment still says it writes nothing, though it now calls loadAccountConfig, which may migrate the machine file and seed usage records."
    fix: "In the ShowAccounts doc comment, replace 'and writes nothing' with 'and writes nothing but the migration of a retired account list that loading the config may run'."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:511
    summary: "The overview's README Settings paragraph still says the hub's gate slots, default recipe and default run profiles sit under the beams' table. It names no farm, account rows, next-account row or warning row."
    fix: "In docs/overview.md, replace 'and under them the hub's gate slots, default recipe and default run profiles.' with a sentence saying a hub settings table under it has a row each for the gate slots, the farm and the default recipe and profiles. It also has a row per Claude account registered on the rendering machine, a row naming the account a new auto worktree gets and why, and a warning row when no account is registered or a retired account key is still set."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountmigrate.go:115
    summary: "The migration's info line always says the retired claude.account_pins is removed, even when the file held no pins, and never says claude.accounts was removed."
    fix: "Build the info line from the retired slice: name each key in it through keyName, joined by ', ', as removed. Add the sentence that the prime and each beam set beam.account instead only when retired holds retiredAccountPinsKey."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountverbs.go#ShowAccounts
    summary: "A blocked account's line reads 'no headroom, five_hour: 100% headroom, a fresh window of 5h00m, 20.0%/h', because expiringQuota ignores BlockedUntil, so the report contradicts itself."
    fix: "In ShowAccounts, print expiringQuota(...).text() only when hasHeadroom is true, and otherwise print 'passed over' in its place. Update the account2 line of TestClaude_ShowAccounts' first case to expect 'no headroom, passed over, blocked until ...'."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountmigrate.go:129
    summary: "numberedRetiredAccounts drops an entry that does not decode without a log. When another entry migrates, the list is removed and that entry vanishes without trace."
    fix: "In numberedRetiredAccounts, when item.Decode fails, log logger.Warn naming the entry's line (item.Line) and the error before continuing. Keep the weight check's silent skip."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/accountstore_test.go#TestMergeUsage
    summary: "mergeUsage's new branch has no test row: a same-reset reading that does not replace the stored window still moves its ReadAt forward."
    fix: "Add a TestMergeUsage row. Stored: five_hour {UsedPercentage: 60, ResetsAt: 100, ReadAt: 10}. Read: five_hour {UsedPercentage: 40, ResetsAt: 100, ReadAt: 20}. Want: five_hour {UsedPercentage: 60, ResetsAt: 100, ReadAt: 20}."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/accountpick_test.go#TestExpiringQuota_Text
    summary: "TestExpiringQuota_Text is a per-helper test whose rows the public-surface tests already pin. TestClaude_AccountOverview's NextReason pins the reading text, and TestClaude_ShowAccounts pins the no-headroom and fresh-window texts."
    fix: "Delete TestExpiringQuota_Text from accountpick_test.go."
  - id: F15
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/accountmigrate_test.go#TestClaude_MigratesTheRetiredAccounts
    summary: "No row checks that the migration drops a retired window threshold outside 1 to 100, or keeps only the first of two entries naming one number."
    fix: "In retiredList, add seven_day: 0 beside five_hour: 80 in the work entry's windows in place of seven_day: 95. Add a second entry {name: other, config_dir: ~/.claude-account2, weight: 1, windows: {five_hour: 50}}. Expect registration 2 with windows {five_hour: 80} and the seed from work."
---

### [BLOCKING] Key named as a literal in the migration warning

**Location:** internal/shuttleengine/claudeengine/accountmigrate.go:40
**Issue:** `logger.Warn("claudeengine: the retired claude.accounts list did not migrate, ...")` spells the key out, while the info line of the same file renders it through `keyName(retiredAccountsKey)`. PATTERN-config-key-names asks for configengine's key-name helper over named constants.

### [BLOCKING] Machine layer file read outside configengine

**Location:** internal/shuttleengine/claudeengine/accountmigrate.go:68
**Issue:** `os.ReadFile(path)` and `yaml.Unmarshal(document, &keys)` read the claude machine layer directly. PATTERN-config-layers: "Only `internal/configengine` reads or stacks a module's layer files and forms their paths." The sibling `heldRetiredAccountKeys` reads the same file through `configengine.Layers`.

### [BLOCKING] Key migration outside hubreconcile with no departure trailer

**Location:** internal/shuttleengine/claudeengine/accountmigrate.go#migrateRetiredAccounts
**Issue:** The engine rewrites the machine layer at every launch or verb, moving a retired key's content into another key and removing the retired keys. PATTERN-config-layers routes key moves and meaning changes through `hubreconcile`. The summary's design decision explains why it did not, but no `Pattern-Departure:` trailer records it, so the parent has to rule which way holds.

### [MEDIUM] The pick ignores the seven-day window's cap on five-hour headroom

**Location:** internal/shuttleengine/claudeengine/accountpick.go#expiringQuota
**Issue:** The pick takes the maximum pace over windows judged one at a time. Headroom in the five-hour window cannot be spent past the seven-day window's headroom, so an account nearly out of weekly quota ranks as the most urgent. That contradicts the Goal's "quota that would otherwise go unused".

### [MEDIUM] Seed lost when an engine without an account directory migrates

**Location:** internal/shuttleengine/claudeengine/accountmigrate.go#migrateRetiredAccounts
**Issue:** `seedMigratedUsage` returns early when `c.worktree.AccountDir` is empty, but the keys are already moved and removed. `internal/boardcli/cli.go:98` builds a keeper with `shuttleengine.Worktree{}` and calls `CheckAccountNumber`, which now migrates. The Goal's "Seed each account's usage on registration" then never happens.

### [MEDIUM] Seed runs after the retired keys are removed

**Location:** internal/shuttleengine/claudeengine/accountmigrate.go#migrateRetiredAccounts
**Issue:** If a seed fails after `configengine.Unset`, the error returns, and no later run retries because `registered_accounts` is no longer empty. `loadAccountConfig` then logs that the list "did not migrate, so it reads as absent", though `Set` already registered the accounts.

### [MEDIUM] Stale help for `lym claude account show`

**Location:** internal/claudecli/cli.go:144
**Issue:** The help still names "its quota use" and "It writes nothing", and it omits the new last line. The diff changed both the report's lines and the verb's writes.

### [LOW] ShowAccounts doc comment says it writes nothing

**Location:** internal/shuttleengine/claudeengine/accountverbs.go:78
**Issue:** It now loads through `loadAccountConfig`, which may migrate.

### [LOW] Overview doc describes the old loose line

**Location:** docs/overview.md:511
**Issue:** The Settings paragraph still names only gate slots, default recipe and profiles under the table.

### [LOW] Info line names the pins removed unconditionally

**Location:** internal/shuttleengine/claudeengine/accountmigrate.go:115
**Issue:** The format string names `keyName(retiredAccountPinsKey)` as removed whatever `retired` holds, and never names `claude.accounts`.

### [LOW] Contradictory line for a blocked account

**Location:** internal/shuttleengine/claudeengine/accountverbs.go#ShowAccounts
**Issue:** The test pins "no headroom, five_hour: 100% headroom, ..." for a blocked account.

### [LOW] Undecodable retired entry vanishes silently

**Location:** internal/shuttleengine/claudeengine/accountmigrate.go:129
**Issue:** `item.Decode` errors are skipped with no log, and the list is then removed.

### [LOW] mergeUsage ReadAt branch untested

**Location:** internal/shuttleengine/claudeengine/accountstore_test.go#TestMergeUsage
**Issue:** Every existing row has ReadAt 0, so the branch can be removed without a failure.

### [LOW] TestExpiringQuota_Text duplicates public-surface coverage

**Location:** internal/shuttleengine/claudeengine/accountpick_test.go#TestExpiringQuota_Text
**Issue:** Its two expected strings are asserted verbatim by `TestClaude_AccountOverview` (NextReason) and `TestClaude_ShowAccounts` (account1 line).

### [LOW] Migration filters untested

**Location:** internal/shuttleengine/claudeengine/accountmigrate_test.go#TestClaude_MigratesTheRetiredAccounts
**Issue:** No row covers registrationValue's dropping of an out-of-range threshold or the first-wins rule for a repeated number.

## Rejected

- code-scope's LOW scope finding on seeding without an account directory: the same defect as F5, merged there.
- code-correctness F3 (misleading log after a partial migration): merged into F6, with its wording change folded into F1's edit of the same line.
- Lock beside the machine file (`lockPathOf(path)`): the machine file sits under `.lym/config`, never tracked, and PATTERN-lym-files forbids `path + ".lock"` only for tracked files.
- Blast radius `accounts`: a failed overview read marks the README's accounts unread rather than breaking the render, and a failed migration is logged without refusing the launch, so the word covers what the diff can break.

```yaml
lens: code-correctness
outcome: reported
```

I reviewed the code-correctness lens: I traced each function and branch the diff adds or changes with one concrete input each, and judged whether the result is right.

**Per function and branch: the case I ran, and the verdict**

- **`accountconfig.parseAccountNumber`**: inputs "02", "0", "-1", "+2" and "2". Only "2" is accepted. Correct.
- **`registeredAccounts`**: keys {"2","1"}. The result is sorted to 1, 2, each with its directory under home. Correct.
- **`validateRegisteredAccounts`**: a key "work", window "hourly", threshold 0 and threshold 101. Each is refused with a way forward. Correct.
- **`checkAccountLayers`**:
  - The machine file holds `accounts: []` (the old template default). The yaml value is non-nil, so it warns with `--unset accounts`, and the file does hold that key. Correct.
  - The hub file holds `registered_accounts: {1: {}}`. It is refused. Correct.
  - The hub file still holds the old `accounts: []`. The default layer reads a retired key as an unknown key and warns, so nothing is refused (configengine/layers.go:84-86, config.go:325). Correct.
- **`warnRetiredAccountKeys`**: the same path and key set twice warns once; an empty key set logs nothing. Correct.
- **`accountenv.resolveLaunchAccount`**:
  - Entry "2" registered: exports `~/.claude-account2`. Correct.
  - Entry "3" unregistered: no export, and the record says `default`. Correct.
  - Entry "1" where `.claude-account1` is a symlink to `~/.claude`: CLAUDE_CONFIG_DIR is unset and the record says "1". Correct.
  - No entry, with the env module pointing at `HOME/elsewhere`: the record's Account is empty. Correct as a record, but see finding 2 for the status line.
- **`launchedAccount.statusLineAccount`**: "" gives `default`; "2" gives "2". The empty case for a non-default directory is finding 2.
- **`PickAccount`**:
  - A hub that registers nothing: returns early. Correct.
  - Home lookup fails: returns the error before taking the lock. Correct.
  - The prime: it is picked now; the change description calls that intended.
  - No logged-in candidate: the entry is deleted. Correct.
  - With keepEntry and an entry held: the file is kept. Correct.
- **`pickAccount`, `leastUsed`, `quotaUse`, `earliestUnblocked`**:
  - Account 2 at {five_hour 85, seven_day 5} against account 1 at {seven_day 40}: use is 85 against 40, so 1 wins. Correct.
  - A tie at 30/30: the strict `&lt;` keeps the earlier entry, the lower number. Correct.
  - A window with `ResetsAt` 0: counts as expired and is ignored. Correct.
  - Every candidate blocked, fallback on: takes the earliest block end. Correct.
  - Fallback off: returns false. Correct.
  - The excluded account is the only one: no candidate, false. Correct.
- **`loggedIn` on darwin**: the directory is missing, so false; it exists, so true. Correct.
- **`resolveAccount`**: an unnamed worktree, entry "default", entry "work" and an unregistered "3" all count as none. Correct.
- **`SwitchAccount`**:
  - Launched as "default": the block is recorded under `default`, it reports false. Correct.
  - Launched as the pre-change name "work" (an `account.json` written before the deploy): it writes `usage/work.json`, then reports false. Harmless.
  - Launched as "2" after 2 was unregistered: it excludes 2 and picks 1. Correct.
  - Only one number registered and it is the launched one: false. Correct.
- **`SetAccount`**: "02" is refused; "3" is refused naming 1, 2; "2" is written. Correct.
- **`CheckAccountNumber`**: 3 against {1,2}: refused with the registered numbers, `default`, `auto` and the `--set`. Correct.
- **`ShowAccounts`**: no registration prints "registers no number"; an account directory that is not told gives zero usage. Correct.
- **`RecordStatusLine` and `statusBarLine`**:
  - `default` in a hub that registers nothing: writes `usage/default.json` and shows `default: [7d: 12.5%]`. Correct.
  - "work" is refused, and nothing is written. Correct.
  - A payload with no window: shows the label alone. Correct.
- **`knownConfigDirs` and `addAccountConfigDirs`**:
  - Home lookup fails: logs a warning, and the env directory is still added. Correct.
  - Entry "3" unregistered: `.claude-account3` is still added. Correct.
  - Entry "work" left from before the change: no directory is added (finding 1).
- **`boardcli.accountText`**:
  - JSON `2`, `-0`, `1.5`, `1e20`: "2"; "0" refused; refused; refused. Correct.
  - JSON `null`: refused with "got &lt;nil&gt;", the same as `profile` treats null. Acceptable.
- **`prepareEntrySettings`**:
  - Unchanged account: no caller check and no registration check. Correct.
  - A task session clears the account with "": the caller check refuses it. Correct.
  - An account change on a running entry: notice. Correct.
  - The settings notice now fires only when run_settings or profile changed. Correct.
- **`checkAccountRegistered`**:
  - "auto", "default" or "": `Atoi` fails, so it passes. Correct.
  - A machine identity that cannot be read: the error is returned. Correct.
  - Owned by another machine: nil. Correct.
- **`EntryOwnedElsewhere`**: the board file is missing, so false; a new entry naming a project takes the project's owner; a prime owner of "" reads as here. These follow its doc.
- **The promote `--account` path**: the entry is already a task with a different account. It runs the caller and registration checks, then `promoteTo` refuses and names the upsert. Correct.
- **`store.promoteTo`**: account "" keeps the note's value; "auto" replaces it. Correct.
- **`refuseBeamFlagOverEntrySettings`**: a project holding account "2" is refused before any write; a project that is already a beam is skipped. Correct.
- **`RefuseAccountSetting` and `PrepareRunSettings`**: beam holding {account: "2"} is refused; another module holding `account` passes. Correct.

**Findings**

1. **MEDIUM · design** · `internal/shuttleengine/claudeengine/transcriptread.go:80-101` (`addAccountConfigDirs`), reached from resume.go `CarryTranscript` (resume.go:74).
   A session launched before the deploy under a named account's `config_dir`, such as `~/.claude-work`, is no longer searched. The worktree's entry still names "work"; `parseAccountNumber` rejects it, so no directory is added. The resume, the carry and the session readers then find no transcript, and `CarryTranscript` reports false.
   Evidence: transcriptread.go `addAccountConfigDirs` (diff 015, lines 445-465) and accountpick.go `resolveAccount` (diff 011, lines 638-660).
   This overlaps the record's legacy `account.json` `config_dir` item, which the scope lens may own.

2. **LOW · design** · `internal/shuttleengine/claudeengine/accountenv.go:60-67` (`statusLineAccount`).
   A session the env module points at a directory no registered account names, such as `HOME/elsewhere`, gets `account.json` Account "". Its status line then runs `statusline 'default'`, so another login's usage overwrites `usage/default.json`, and its line shows `default:`.
   The added entry records a reading as default's only for a session on `default`.
   Evidence: accountenv.go `resolveLaunchAccount` fallback branch (diff 010, lines 383-398), and the test row `AnEnvModuleDirectoryNoAccountNamesShowsDefault` (diff 010, lines 555-557) expecting status line "default".

**Tool calls**

- First: grepped `internal/configengine/layers.go` for its retired-key and machine-category handling, to see whether a hub or worktree file still holding the old `accounts` or `account_pins` keys is refused after the deploy. The manifest held no configengine code.
- Second: read `layers.go` 80-110 and 280-312 and the retired-key note in `config.go`, for how the default and local layers treat a retired machine key. The manifest lacked these.

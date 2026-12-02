```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function, branch and error path the diff adds or changes with one concrete input.

**Functions and branches traced**

1. `accountregistry.go` `registeredNumbers`:
   - With no record: `ReadJSON` reports not found (a missing lock is tolerated), `updateRegistry` seeds it and the seeded numbers come back. Correct.
   - With a present empty record: it returns `[]` and seeds nothing. Correct.
   - With corrupt JSON: it returns an error. Correct as code, but see F5.
2. `updateRegistry`:
   - With `found=false` it seeds and then mutates, all under one write lock. Correct.
   - With mutate appending a duplicate or a 0, `sortedNumbers` compacts the duplicate and drops numbers below 1. Correct.
3. `seedNumbers`:
   - With a home that does not exist it returns nil. Correct.
   - It skips `.claude-account5` when it is a file, and `.claude-account3` when it links to `.claude`. Correct.
   - It skips `.claude-account02` and `.claude-accountx`. Correct.
4. `RegisterAccount`:
   - With n=0 it refuses. Correct.
   - With a directory that links to `~/.claude` it refuses and the registry is unchanged. Correct.
   - With an absent directory where linking fails partway, the result is wrong (F1).
   - With `~/.claude-account<n>` as a regular file or a dangling link, the result is wrong (F2).
5. `makeAccountDir`:
   - With `~/.claude` lacking an entry, that entry is skipped. Correct.
   - When `CreateFileLink` refuses, the state is left inconsistent (F1).
6. `UnregisterAccount`:
   - With no record, it seeds, then removes n. Correct.
   - With n not registered, nothing changes and there is no error. Correct.
7. `OperatorLaunch`:
   - With an unregistered n it refuses, naming register. Correct.
   - With `requireLogin=false` on an account with no login it builds the launch. Correct.
   - With a directory that resolves to the default one, `env.dir` is empty, so `Env` holds an empty value and the variable is unset. Correct.
   - In a hub whose `claude.yaml` fails to load it refuses, even for login. That is acceptable.
8. `migrateRetiredAccounts`:
   - With empty `Dirs`, the layers are empty and nothing happens. Correct.
   - With the list present and the registry absent, it seeds and then appends. Correct.
   - The lock order is the machine lock, then the registry lock; no other path takes them in reverse. Correct.
   - It adds a number whose directory links to `~/.claude` without the check register applies. Launches tolerate such a number, so this is minor (F4).
9. `readMachineAccountKeys` and `held`:
   - With no machine layer it returns zero keys. Correct.
   - A key with an explicit null value has `Kind` ScalarNode, so it counts as held. Correct.
10. `retiredAccountConfigDirs`:
    - A non-sequence list yields nil. Correct.
    - An entry with `~/` is expanded against home. Correct.
11. `usable`: I traced four rows.
    - `{default, default}` gives false. Correct.
    - `{auto, 2}` gives true. Correct.
    - `{2, 2}` gives true. Correct.
    - `{2, 1}` gives false. Correct.
12. `checkHeldRow` (its default branch removed): it is only reached with usable rows, which are numbered. Correct.
13. `settleRow`, `launchConfigDir` and `SwitchAccount`:
    - With a registry that fails to read, `settleRow` and `SwitchAccount` return the error. Correct.
    - `launchConfigDir` falls back to `rowConfigDir`. Correct.
14. `RecordStatusLine`:
    - On `default` it shows the line and writes no file. Correct.
    - On `"3"` (unregistered) it refuses. Correct.
    - On `"work"` the number parses to 0 and is not found, so it refuses. Correct.
15. `hasHeadroom`, `earliestUnblocked` and `nextAutoPick`:
    - With every candidate blocked and the fallback on, the earliest `BlockedUntil` wins and a tie goes to the lower number. Correct.
    - An account at 100% with no block is eligible, at rate 0. Correct, as D9 intends.
16. `expiringQuota`: with no readings, both windows are fresh at 100. Correct.
17. `CheckAccountNumber`: it migrates, reads the registry, finds or refuses. Correct.
18. `HasMachineLayer`:
    - For claude, with no machine keys and retired machine keys, it is true. Correct.
    - The gate module already has machine keys, so it is unchanged. Correct.
19. `claudecli` `parseAccountNumber`:
    - `"02"`, `"0"`, `"-1"` and `""` are all refused with a way forward. Correct.
20. `runCmd` and `accountArgs`:
    - `run 2` gives before=`[2]` and no claude arguments. Correct.
    - `run -- --continue` gives before=`[]` (the chooser) and passes `--continue`. Correct.
    - `run 2 3` gives the Args error. Correct.
21. `chosenAccount`:
    - With stdin that is not a terminal and no account, it refuses. Correct.
    - With an empty registry, it refuses naming register. Correct.
    - With an EOF and an empty line, `parseAccountNumber("")` refuses. Correct.
    - With a number not in the list, it refuses. Correct.
22. `startOperatorSession`:
    - With claude not found, `Run` returns a non-`ExitError` and the result is the install way forward. Correct.
    - With a non-zero exit, that code is returned. Correct.
    - With a child killed by a signal, `ExitCode()` is -1, which is set as the exit code (F6).
23. `addAccountLauncher` and `removeAccountLauncher`:
    - When `Locate` or `LymBinary` fails, the result is a warning and the registry change stands. Correct.
24. `machineKeeper`: outside any repository the resolve fails, so `Dirs` is empty. Correct.
25. `desktoplauncher` `AddAccount`, `RemoveAccount`, `AccountNumbers` and `launcherNames`:
    - `RemoveAccount` on an absent launcher returns no error. Correct.
    - `lym-account-02` and `lym-account-x` are ignored. Correct.
    - `content` for the all-hubs launcher keeps the verb `machine start`. Correct.
    - The WSL check now covers the verb. Correct.
26. `machinecli` `keepAccountLaunchers`:
    - It adds a missing launcher, rewrites one that stands and removes an unregistered one. Correct.
    - When the registry read fails, it returns before removing anything, so no launcher is wiped. Correct.
    - When `AddAccount` fails on the first number, it returns early, leaving later numbers unadded and unregistered ones unremoved until the next start. This degrades to a warning. Acceptable.
27. `registeredAccountNumbers` with no keeper returns nil. Unreachable in production.

**Findings**

- **F1 — MEDIUM, design.** `internal/shuttleengine/claudeengine/accountregistry.go`, `RegisterAccount` and `makeAccountDir`.
  - A link that fails after `os.Mkdir` leaves the account directory created, partly linked and unregistered.
  - A retry then finds the directory present, links nothing and registers it.
  - So the shared entries are never linked, and no error says so.
  - This is certain on native Windows, where `fslink.CreateFileLink` refuses (PATTERN-lym-files, "Filesystem links"). There, `settings.json` and `CLAUDE.md` always fail after `plugins` is junctioned.
  - Evidence: `accountregistry.go` diff, part 2 lines 552–587 (`Lstat` absent → `makeAccountDir`; on error, return without cleanup); `pattern/PATTERN-lym-files.md` on `CreateFileLink`.
  - Fix: remove the directory on a failed link (or link into a temp directory and rename it into place), and skip file links on Windows with a warning.
- **F2 — LOW, design.** `accountregistry.go`, `RegisterAccount`.
  - When `~/.claude-account<n>` exists as a regular file or as a dangling symlink, `os.Lstat` succeeds and the number is registered.
  - Its "directory" cannot hold a login, and the seed would skip it (`seedNumbers` requires `IsDir`).
  - So register and seed disagree.
  - Evidence: part 2 lines 552–558 against `seedNumbers` lines 506–508.
- **F3 — LOW, design.** `accountswitch.go`, `SwitchAccount`.
  - A run launched on `default` still writes `BlockedUntil` into `usage/default.json` through `recordBlocked`.
  - D2 has a usage record naming `default` read as none, so the write is dead state that nothing reads.
  - Evidence: `accountswitch.go` lines around `recordBlocked(worktree.AccountDir, launched.Account, until)`; `TestClaude_SwitchAccount` row `ADefaultRowRecordsTheBlockOnTheDefaultAccountAndReportsFalse` still pins it (part 2 line 648).
- **F4 — LOW, design.** `accountmigrate.go`, `migrateRetiredAccounts` and `numberedRetiredAccounts`.
  - A migrated `~/.claude-account<n>` that resolves to `~/.claude` is registered.
  - Register refuses such a number and the seed skips it, so the migration admits a number the other two entry points keep out.
  - Evidence: part 1 lines 685 and 739–741; register's check at part 2 lines 548–550.
- **F5 — LOW, design.** `accountregistry.go`, `registeredNumbers` and `updateRegistry`.
  - A registry that fails to decode makes every launch, pick, set and status line refuse.
  - The error is "claudeengine: read the Claude account registry: …" with no way forward.
  - The constraint "every new refusal names its way forward" applies.
  - Evidence: part 2 lines 435–438 and 469–470.
- **F6 — NIT, design.** `internal/claudecli/machine.go`, `startOperatorSession`.
  - When the child is killed by a signal, `exitErr.ExitCode()` returns -1.
  - That value is handed to `clihelp.SetExit`, so the verb exits 255 rather than with a conventional 128+signal code.
  - Evidence: diff 005 lines 532–537.

I made no tool calls and created no throwaway repositories.

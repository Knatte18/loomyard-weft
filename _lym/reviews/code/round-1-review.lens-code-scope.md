```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's goal points and the record's added entries.

**Per decision (board entry `## Goal`, plus the added entries)**
- **G1** `claude.account_letters`, refused in the worktree layer: built by `claudeengine/config.go` (key and `CategoryCrossPair`), `accountletters.go` `refuseWorktreeAccountLetters`, `accountconfig.go` `checkAccountLayers` and `template.yaml`.
- **G2** `claude.account_numbers` as a Machine key: built by `config.go` (`CategoryMachine`, `ConfigOpenMaps`) and `template.yaml`.
- **G3** the positional default: built by `accountletters.go` `letterMap.number` and `beamsetting.AccountLetterPosition`.
- **G4** the hub's letters while no list is set: built by `letterMap.hubLetters`, `HubLetters` and `hubCandidates`.
- **G5** the refusal of an unlisted letter: built by `readChoice`/`unlistedRefusal`, `CheckAccountValue` and boardcli `checkAccountValue`. A beam.yaml write through `lym config beam --set` is not refused at the write, only at resolution. That is correctness, not scope.
- **G6** the refusal of a list write that drops a named letter: built by `hubgeom/accountletters.go` (`HubConfigChecks`, `checkAccountLetterList`) and `configcli/hubwide.go` `checkHubModule`.
- **G7** the launch refusal naming register, login and the map key: built by `accountrow.go` `unregisteredRefusal`, `checkLogin(letter)`, `pickRow` and accountenv `unboundAccount`.
- **G8** the glossary's account line: built by `heddleengine/glossary.md`, which matches D3's text word for word.
- **G9** (D4's letter form) login and run take a letter, and the chooser shows letters: built by `claudecli/machine.go` (`accountNumberOf`, `chosenAccount`), `cli.go`, `doc.go`, and `RegisteredAccount.Letters` with `RegisteredAccounts`.
- **G10** auto or a letter in every validator: built in `beamsetting` (`ReadAccount`), `dobbyengine` (`checkTaskSetting`), `boardengine` (`CheckAccount`), `boardcli` (`accountText`, `checkAccountValue`) and `claudeengine` (`readChoice`).
- **G11** the template default becomes `auto`: built by `dobbyengine/template.yaml`.
- **G12** every launch, no worktree included, runs on a registered number with its directory exported: built by `accountenv.go` `resolveLaunchAccount`, `unboundAccount`, `accountLaunch` and `launchConfigDir`.
- **G13** a launch with no logged-in account is refused: built by `unboundAccount` and `pickRow`.
- **G14** `default`, legacy 1–26 and numbers above 26 read as D1 states: built by `ReadAccount`, `readChoice`, `checkTaskSetting` and `CheckAccount`. Whether the "counts as listed" property survives the dobbyengine lookup is correctness, not scope.
- **G15** the row's pick record {letter, number}: built by `accountRow.Letter`/`number()` and `HeldAccount.Pick`/`AccountPick`.
- **Exports** (setting to letter and number, the hub's letters, the pick record): built by the `ResolveAccount`, `HubLetters` and `AccountPick` capability methods.
- **The walk**: excluded by the entry ("D1's steps but the walk"), and no change builds it. Correct.
- **Added entry "Lettered accounts wait for config-version-skew"**: an ordering instruction, no code. This part has no walk, so no change is needed.
- **Added entry F15**: it deletes a line in the record itself, so no diff change is needed.

**Per change**
- **Letter-forms reader** (beamsetting constants, `ReadAccount`, `AccountLetter*`, plus its test): traces to G10 and G14.
- **Validators** (dobbyengine `checkTaskSetting` and doc; boardengine `CheckAccount` and doc; boardcli runsettings, `cli.go` help and doc): trace to G5, G10 and G14.
- **Claude config keys and their load checks** (`config.go`, `template.yaml`, `checkAccountLetterKeys`, `refuseWorktreeAccountLetters`): trace to G1 and G2.
- **The letter map** (`accountletters.go` whole): traces to G3, G4, G5 and Exports.
- **Row resolution and the pick record** (`accountrow.go`, `accountkeeper.go` `HeldAccount`, `shuttleengine/accountkeeper.go` types): trace to G7, G15 and Exports.
- **The numbered launch** (`accountenv.go`; `accountregistry.go` `OperatorLaunch`/`accountLaunch` signature): traces to G12 and G13.
- **The capability methods** (`CheckAccountValue`, `ResolveAccount`, `HubLetters` in `accountverbs.go`): trace to G5, G9 and Exports.
- **`ShowAccounts`/`AccountOverview` letters, and auto candidates limited to the hub's letters**: forced by G4 and G9. The acceptance criterion "auto takes its candidates from A and B" covers it.
- **`SwitchAccount` hub candidates, writing the letter into the row**: forced by G15.
- **The list-write check** (`hubgeom` file, `doc.go`; `configcli` `hubwide.go`, `doc.go`): traces to G6.
- **claudecli login, run and chooser**: traces to G9.
- **The glossary line**: traces to G8.
- **`dobbyengine/template.yaml`**: traces to G11.
- **`docs/reference/claude-accounts.md`, the package `doc.go` files and the claudecli help texts**: forced docs.
- **Test updates** (claudeengine tests; `hubgeom` integration fixtures `default` → `auto`; `boardcli` and `dobbyengine` tests; `shuttleparity` fixture with a logged-in account 1): forced by the traced changes.
- **`launchedAccount.Letter`** in the run directory's `account.json`: traces to none. See finding 1.
- **The `lym board list --text` cell rendered as `runs on <letter> (number <n>)`**: only partly forced (`HeldAccount.Account` became `Pick`), and the format is a sibling task's. See finding 2.

**Findings**

1. **LOW, scope:** `internal/shuttleengine/claudeengine/accountenv.go:41`, `launchedAccount.Letter`.
   - The run directory's `account.json` gains a `letter` key that no goal point asks for.
   - G15 puts the pick record on the worktree row only.
   - The per-launch record is the sibling task account-pick-admission's ("a launch writes only the row's pick record"; the resume reads the run directory).
   - Evidence: diff 011 lines 41–42 and 136; board entry body "The worktree row's pick record holds the letter and number it took"; `lym board get account-pick-admission`.
   - Fix: drop the field and its test expectations, or keep it and leave the parent to rule.

2. **LOW, scope:** `internal/boardcli/accountlisting.go:91-92`, plus `boardcli/doc.go` and `boardengine/listedaccount.go` doc.
   - The listing cell's new form, `runs on A (number 1)`, is D14's.
   - The sibling task account-task-account owns D14: "lym board list --text show the resolved setting and … the latest session's letter, such as auto → B".
   - The `HeldAccount.Pick` change forces only a minimal edit, such as keeping `runs on <number>` from `Pick.Number`.
   - The docs (`docs/reference/claude-accounts.md`) now fix a format the sibling will replace.
   - Evidence: diff 003 lines 78–79 and 205; `lym board get account-task-account` body, D14.
   - Fix: render only the number as before, and leave the letter form to account-task-account.

No goal point lacks a building change. I created no throwaway repositories.

Tool calls:
- `lym board get account-task-account` and `lym board get account-pick-admission`: to check which sibling tasks own the board rendering and the per-launch record. The manifest held only this task's entry.

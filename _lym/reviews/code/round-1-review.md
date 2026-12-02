---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/config.go#checkTaskSetting
    summary: "A legacy account number from 1 to 26 loses its counts-as-listed status before any launch reads it, so on a hub whose claude.account_letters lacks its letter every real launch of that worktree is refused, against D1 and the acceptance criterion that `2` reads as `B` while the list holds only `A`."
    fix: "Keep the legacy form all the way to the engine, in three places. (1) internal/dobbyengine/config.go checkTaskSetting: answer beamsetting.AccountFormLegacyNumber as the value's plain decimal text (the `text` it read), never as `letter`; keep AccountFormLetter answered as the letter and AccountFormAuto as beamsetting.AccountAuto. Update its doc comment, the LookupAccount doc in tasksetting.go and the beam.account bullet in internal/dobbyengine/doc.go to say a legacy number is answered in decimal, and change the TestLookupAccount rows that now want \"C\"/\"B\" for a numeric file or entry value back to the decimal text. (2) internal/shuttleengine/claudeengine/accountrow.go resolveSetting: write the row as accountRow{Value: value, Letter: choice.letter, Account: account.id()} for a letter or legacy-number value, so a held task row re-resolved by decideRow from held.Value still reads as a legacy number. (3) accountRow.usable: read r.Value with beamsetting.ReadAccount and accept form AccountFormAuto, or form AccountFormLetter or AccountFormLegacyNumber whose letter equals r.Letter, still requiring a numbered Account and a valid Letter (a row an older build wrote, with no letter, stays unusable). Update the rows ALegacyNumberSettingReadsAsItsLetter in accountrow_test.go and ALegacyNumberIsWrittenAsItsLetter in accountverbs_test.go to want Value \"2\", and add one regression row to TestPrepare_SettlesTheRowAtLaunch on a hub whose list is [A] with setting \"2\" that launches twice and wants the row {Value 2, Letter B, Account 2} both times. Unverified: whether the board README or BeamModes rendering of a legacy value shown in decimal needs any change; the listing cell in internal/boardcli/accountlisting.go then shows `runs on B (number 2)` for an entry value of 2, which is acceptable."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/keynames.go:8
    summary: "PATTERN-code-conventions (named constants): the claude config module name is now declared twice, as claudeengine's configModule and as beamsetting.AccountLettersModule, and hubgeom.HubConfigChecks keys the letter-list check on the second, so a rename of one silently stops the hub-wide write check from running."
    fix: "Make the beamsetting constant the one declaration: in internal/shuttleengine/claudeengine/keynames.go set `const configModule = beamsetting.AccountLettersModule` (import github.com/Knatte18/loomyard/internal/beamsetting, which the package already imports in accountletters.go), and in internal/shuttleengine/claudeengine/config.go ConfigSpec replace the literal `Name: \"claude\"` with `Name: configModule`. In accountletters.go, accountLettersKeyName may then use keyName(accountLettersKey)."
  - id: F3
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/beamsetting/beamsetting.go#AccountFormsText
    summary: "PATTERN-code-conventions (named constants): AccountFormsText spells the value auto as a literal beside the AccountAuto constant declared in the same file, where the code it replaces rendered the value from the constant."
    fix: "In internal/beamsetting/beamsetting.go declare `const AccountFormsText = AccountAuto + \", a letter A to Z, or a legacy account number 1 to 26\"` (AccountAuto is an untyped string constant, so the concatenation is a constant expression)."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountletters.go#refuseWorktreeAccountLetters
    summary: "A hub worktree's own claude.yaml holding `account_letters: []` passes the worktree-layer refusal, yet a higher layer's list replaces the lower one whole (internal/configengine/doc.go:46), so it silently clears the hub's list for that worktree and every letter then counts as listed; D3 refuses a worktree layer that sets the key."
    fix: "In refuseWorktreeAccountLetters refuse whenever the worktree layer's document holds the account_letters key at all (keys.AccountLetters.Kind != 0), whatever its value, and add a row to the letterLayers table in internal/shuttleengine/claudeengine/config_test.go whose worktree file holds `account_letters: []` and wants the refusal. Unverified: whether any seed or reconcile writes the template's `account_letters: []` into a hub worktree's own claude.yaml; if one does, it must leave the key out."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubgeom/accountletters_test.go
    summary: "The hub-wide list-write refusal is tested only through the pure comparison checkNamedLetters; nothing drives namedAccountLetters' read of board entries and beam.yaml files or checkAccountLetterList, so a break there would let a list write strand stored letters with no test failing."
    fix: "Add one tier1 test in internal/hubgeom (hubforge hub, as the package's *_integration_test.go files build one) that writes a board.json with one entry whose account is \"B\" and one whose account is \"2\", writes the hub's claude.yaml default layer with `account_letters: [A]`, calls checkAccountLetterList(h.BoardDir()) and asserts the refusal names the \"B\" entry's slug and does not name the \"2\" entry. Unverified: the exact hubforge helper names; reuse those the existing hubgeom integration tests call."
  - id: F6
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/boardcli/accountlisting.go:91
    summary: "The listing cell's new letter form `runs on A (number 1)` is rendering the board entry's Exports line assigns to the sibling task account-task-account; the HeldAccount.Pick change forces only the number."
    fix: "Render the cell from held.Pick.Number as before (`runs on <n>`), keeping the comparison on the pick's letter, and revert the matching wording in internal/boardcli/doc.go, internal/boardengine/listedaccount.go and docs/reference/claude-accounts.md along with the want map in internal/boardcli/accountlisting_integration_test.go."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/accountenv.go:41
    summary: "launchedAccount gains a Letter written into each run directory's account.json, a per-launch record the board entry's Exports line assigns to the sibling task account-pick-admission; this entry asks only for the pick record on the worktree row."
    fix: "Drop the Letter field from launchedAccount and the letter argument of accountLaunch, and remove the Letter expectations from the launch-record assertions in accountenv_test.go, accountrow_test.go, accountswitch_test.go and command_test.go."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: README.md:121
    summary: "Docs and doc comments the diff leaves untouched still describe an account value as default, auto or an account number: README.md:121, internal/shuttleengine/worktree.go:35, internal/dobbyengine/config.go:180, internal/boardengine/beammodes.go:44, and RecordStatusLine's doc in accountverbs.go calls default the default login."
    fix: "Reword each of those five sites to say the value is auto or a hub letter, an older build's default and account number 1 to 26 reading as auto and as the letter at that position, and in RecordStatusLine's doc call default the name a session an older build launched carries, never the default login."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/claudecli/machine.go#accountNumberOf
    summary: "lym claude login auto and lym claude run default are accepted and start the operator's session on whatever account the auto pick takes now, a form neither verb's help, doc or the reference doc offers."
    fix: "In accountNumberOf, refuse a text that beamsetting.ReadAccount reads as beamsetting.AccountFormAuto before calling keeper.ResolveAccount, with a message naming the letter or number forms, as in `lym claude login B` or `lym claude login 2`, as the way forward."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/accountletters_test.go#TestClaude_HubLetters
    summary: "TestClaude_HubLetters is a narrow test the broad TestClaude_ResolveAccount_ReadsEveryFormOfTheSetting could hold; its auto assertion repeats that table's AutoTakes rows and only the HubLetters return value is new."
    fix: "Add registered, wantLetters and wantListed fields to the TestClaude_ResolveAccount_ReadsEveryFormOfTheSetting table, assert engine.HubLetters() in its loop when wantLetters is set, move the three HubLetters rows into it, and delete TestClaude_HubLetters."
---

### [BLOCKING] A legacy number loses its counts-as-listed status before the launch reads it

**Location:** `internal/dobbyengine/config.go#checkTaskSetting`

**Issue:** D1 says a legacy number from 1 to 26 reads as its letter and counts as listed even while the hub's list lacks that letter.
The diff keeps that property only where claudeengine reads the raw value: `ResolveAccount` and `CheckAccountValue`.
Every real launch takes a different path:
- `hubgeom.worktreeAccount` (`internal/hubgeom/engineworktree.go:57`) reads `beam.account` through `dobbyengine.LookupAccount`.
- `lookupWithPlace` passes every file and entry value through `checkTaskSetting`.
- `checkTaskSetting` answers `AccountFormLegacyNumber` as the letter, so a stored `2` reaches claudeengine as `"B"`.
- `readChoice("B")` then sees a letter written as a letter, and `unlistedRefusal` fires when the list is `[A]`.

A second path fails the same way.
`resolveSetting` stores `Value: choice.letter`, and `decideRow` re-resolves a held task row from `held.Value` at every launch.
So a row that `SetAccount("2")` or `PickAccount` wrote is refused at the next launch too.

The acceptance criterion's case passes its test only because `ALegacyNumberReadsAsItsLetterEvenWhenTheListLacksIt` calls `ResolveAccount` directly.
The fix adds the regression row through a launch.

### [BLOCKING] The claude config module name is declared twice

**Location:** `internal/shuttleengine/claudeengine/keynames.go:8`

**Issue:** `beamsetting.AccountLettersModule = "claude"` is a new declaration of the name that `claudeengine`'s `configModule` already holds, and `ConfigSpec` spells the same name again as a literal.
`hubgeom.HubConfigChecks` keys the letter-list check on the beamsetting constant, and `configcli.checkHubModule` matches that key against `module.Name`.
If the two drift apart, the check stops running and nothing fails.
PATTERN-code-conventions asks for one named constant, referenced everywhere.

### [BLOCKING] AccountFormsText spells auto as a literal

**Location:** `internal/beamsetting/beamsetting.go#AccountFormsText`

**Issue:** The refusal text names the values a setting takes, and spells `auto` as a literal beside `AccountAuto`, declared a few lines above.
The messages it replaces in boardcli, boardengine and dobbyengine rendered the value from the constant.
PATTERN-code-conventions asks for one named constant, so a renamed value cannot leave the refusal text stale.

### [MEDIUM] An empty letter list in a worktree file slips past the worktree-layer refusal

**Location:** `internal/shuttleengine/claudeengine/accountletters.go#refuseWorktreeAccountLetters`

**Issue:** The check refuses only a non-empty sequence.
`internal/configengine/doc.go:46` states that a higher layer's list replaces the lower one whole.
So `account_letters: []` in a hub worktree's own file clears the hub's list for that worktree, and every letter then counts as listed.
D3 refuses any worktree layer that sets the key.

### [MEDIUM] The list-write refusal has no test past its comparison

**Location:** `internal/hubgeom/accountletters_test.go`

**Issue:** `TestCheckNamedLetters` feeds hand-built places to `checkNamedLetters`.
No test reaches the parts that can break:
- `namedAccountLetters`: the board read, the legacy-number skip, and the prime's and beams' `beam.yaml` reads;
- `checkAccountLetterList`: the keeper's read of the list.

A break in either lets a hub-wide write drop a letter that stored entries still name, the state the D3 refusal exists to prevent.

### [LOW] The listing cell's letter form belongs to the sibling rendering task

**Location:** `internal/boardcli/accountlisting.go:91`

**Issue:** The board entry's Exports line says account-task-account renders the pick record on the board.
The `HeldAccount.Pick` change forces only a switch to `Pick.Number`.
The new `runs on <letter> (number <n>)` form, and the docs that describe it, go further than this entry asks.

### [LOW] account.json gains a letter no goal point asks for

**Location:** `internal/shuttleengine/claudeengine/accountenv.go:41`

**Issue:** The entry puts the pick record on the worktree row only.
The per-launch record of the pick is the sibling account-pick-admission's to write, per the Exports line, yet this diff already writes `letter` into every run directory's `account.json`.

### [LOW] Docs outside the diff still describe default and numbers as the account forms

**Location:** `README.md:121`

**Issue:** `README.md:121`, the doc of `WorktreeAccount.Value` (`internal/shuttleengine/worktree.go:35`), dobbyengine's `LoadConfig` doc (`internal/dobbyengine/config.go:180`) and `BeamMode.Account`'s doc (`internal/boardengine/beammodes.go:44`) still describe the value as `default`, `auto` or an account number.
`RecordStatusLine`'s doc still calls `default` the default login.
`LookupAccount` now answers `auto` or a letter.

### [LOW] login and run accept auto and default

**Location:** `internal/claudecli/machine.go#accountNumberOf`

**Issue:** Any non-numeric text goes to `keeper.ResolveAccount`, which reads `auto` and `default` as an auto pick.
So `lym claude login auto` starts the operator's session on whatever account that pick takes now, a form no help text or doc offers.

### [LOW] TestClaude_HubLetters is a narrow test the broad resolution table can hold

**Location:** `internal/shuttleengine/claudeengine/accountletters_test.go#TestClaude_HubLetters`

**Issue:** Its `ResolveAccount("auto")` assertion repeats the `AutoTakes…` rows of `TestClaude_ResolveAccount_ReadsEveryFormOfTheSetting`.
Only the `HubLetters()` return value is new coverage, which fits in that table.

## Rejected

- code-tests MEDIUM "legacy number counts as listed has no test through a real launch": a duplicate of F1; F1's fix carries the regression row.
- Handler's check of whether tests outside the engine now read the operator's real account registry: every package whose tests build a Claude launch runs under `tmuxkit.Main`, which points `XDG_STATE_HOME` at a temporary directory, so no defect.
- Handler's check of the template default changing from `default` to `auto` without a `configreg.Reinterpretation`: `beam.account` lives in no hub base file, and D1 itself settles that `default` reads as `auto` with the walk left to another part, so no defect.

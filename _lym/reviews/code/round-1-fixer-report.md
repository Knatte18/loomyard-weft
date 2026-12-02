---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Fixed as proposed in all three places, except usable() accepts an auto row only when r.Value is exactly auto, not any value ReadAccount reads as AccountFormAuto: that form includes default, which no writer produces on a numbered, lettered row, and the exact match keeps the old behaviour. The self-check also found the listing cell comparing the pick's letter with a decimal legacy value, so it now compares with the letter that value reads as."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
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
---

# Fixer-report, round 1

## Changes

- **F1** (commits `account: fix F1, F7, F8`, `claudeengine: fix F1`, `boardcli: fix F1, F6`):
  - `dobbyengine.checkTaskSetting` answers a legacy number as its plain decimal text, a letter as itself and auto as `auto`.
    Its doc, `LookupAccount`'s doc, `LoadConfig`'s doc and the `beam.account` bullet of `dobbyengine/doc.go` say so.
  - `TestLookupAccount`'s rows, `TestEngineWorktree`'s four expected values and the rows `ALegacyNumberSettingReadsAsItsLetter` and `ALegacyNumberIsWrittenAsItsNumberWithItsLetter` (renamed) want the decimal text as the row value.
  - `resolveSetting` writes `accountRow{Value: value, Letter: choice.letter, Account: ...}`.
    `usable` reads `Value` with `ReadAccount` and accepts auto exactly, or a letter or legacy number that reads as the row's own letter.
  - New row `ALegacyNumberOutsideTheHubsListStaysLaunchableAtEveryLaunch` in `TestPrepare_SettlesTheRowAtLaunch`: list `[A]`, setting `2`, two launches, row `{2, B, 2}` both times.
    The table gained `list` and `twice` fields.
  - Fixed differently: `usable` accepts the auto form only as the exact text `auto`.
    The proposal's "form AccountFormAuto" also accepts `default`, which would make a row with a numbered account and a letter but the value `default` usable, where it read as no row before.
  - Self-check follow-up: `resolveListedAccount` compares the pick's letter with the letter the entry's value reads as, so a decimal legacy value does not add a redundant `runs on <n>`.
    `docs/reference/claude-accounts.md`'s Rows section no longer lists "a number as its value" among unusable rows.
- **F2**: `claudeengine`'s `configModule` is `beamsetting.AccountLettersModule`, `ConfigSpec` uses `configModule`, and `accountLettersKeyName` is `keyName(accountLettersKey)`.
  The self-check found a third declaration, `Name: "claude"` of the engine registry's config module in `shuttleengines.go`; it now reads `claudeengine.ConfigSpec().Name`.
- **F3**: `AccountFormsText` is `AccountAuto + ", a letter A to Z, or a legacy account number 1 to 26"`.
- **F4**: `refuseWorktreeAccountLetters` refuses any `account_letters` key in a hub worktree's file.
  Row `a hub worktree's own file that sets an empty list is refused` in `TestLoadConfig`; its table now carries `worktreeFile`.
  The unverified fact is checked: a hub worktree's file is sparse and a reconcile adds nothing to it (`internal/configsync/configsync.go`, `ReconcileAll`), so no real writer puts the template's empty list there.
  The test helper `engineWith` did marshal the whole `Config` into a worktree layer, empty list included; it now leaves that line out.
  `TestClaude_ShowAccounts`' expected row text reads `row 1`, since `SetAccount("1")` now keeps the value as written.
- **F5**: `internal/hubgeom/export_test.go` exposes `CheckAccountLetterList`; the tier1 test `TestCheckAccountLetterList_NamesTheEntriesWhoseLetterTheListLacks` in `accountletters_integration_test.go` builds a hubforge hub with a board entry on `B` and one on `2`, a default-layer list `[A]`, and wants the refusal to name the first and not the second.
  It lives in the external test package because `hubforge` depends on `hubgeom`, so an in-package test would cycle.
- **F6**: the listing cell renders `runs on <n>` from `held.Pick.Number`; `boardcli/doc.go`, `boardengine/listedaccount.go`, `claude-accounts.md` and the want map of `accountlisting_integration_test.go` are reverted to that wording.
- **F7**: `launchedAccount` lost `Letter`; `accountLaunch` takes the number alone and its six callers follow.
  The Letter expectations left `accountenv_test.go`, `command_test.go`, `accountswitch_test.go` and `accountrow_test.go`.
  The commit carries `Loosened-Check` trailers for the removed expectations.
- **F8**: README, `WorktreeAccount.Value`, `LoadConfig`'s doc, `BeamMode.Account` and `RecordStatusLine`'s doc reworded.
- **F9**: `accountNumberOf` refuses a text `ReadAccount` reads as auto, naming `lym claude login B` and `lym claude login 2`.
  No test added: the finding is a defect, not a coverage gap.
- **F10**: `TestClaude_HubLetters` is deleted; its rows live in `TestClaude_ResolveAccount_ReadsEveryFormOfTheSetting` through `registered`, `wantLetters` and `wantListed`, which asserts `HubLetters()`.

## Gate repair

The comment gate refused six comments in `beammodes.go`, `dobbyengine/config.go` (two), `accountletters_integration_test.go`, `accountrow.go` and `worktree.go`.
Each is now one sentence per line and under 120 characters; no code changed.

## Red-checks

Each break was made in the working tree after the real change was committed, the test run through `lym gate test`, and the break restored; `git diff` was empty afterwards.

- `TestPrepare_SettlesTheRowAtLaunch/ALegacyNumberOutsideTheHubsListStaysLaunchableAtEveryLaunch` and `/ALegacyNumberSettingReadsAsItsLetter`: failed with `resolveSetting` writing `Value: choice.letter`.
- `TestLoadConfig/a_hub_worktree's_own_file_that_sets_an_empty_list_is_refused`: failed with the old sequence-only check.
- `TestClaude_ResolveAccount_ReadsEveryFormOfTheSetting/AListIsTheHubsLettersInOrderWhateverIsRegistered`: failed with the sort in `hubLetters` removed.
- `TestLookupAccount` rows: five failed with `checkTaskSetting` answering a legacy number as its letter.
- `TestCheckAccountLetterList_NamesTheEntriesWhoseLetterTheListLacks`: failed with `namedAccountLetters` counting every valid form, not only a letter.
- Not red-checked: the `usable` change to the exact auto text, which the self-check proposed after the red-checks; no writer produces the row it guards against, and the tier0 and tier1 runs stay green.

## Self-check

- fix-code-correctness, LOW: `usable` accepted `default` as an auto value. Fixed as proposed by the fork: the exact auto text (under F1).
- fix-consistency, LOW: `claude-accounts.md` Rows section still listed a number as an unusable row value. Fixed.
- fix-consistency, LOW: `rowKeep` and `decideRow` docs. The fork flagged nothing further; no change.
- fix-consistency, LOW: a legacy-number entry always listed `runs on <n>`. Fixed (listing compares letters), merged with the proposal lens' second finding.
- fix-proposal, LOW: `usable` accepting `default`. Duplicate of the correctness finding; fixed once.
- fix-proposal, LOW: listing cell comparison. Duplicate of the consistency finding; fixed once.
- fix-affected-set: no findings; it named the `shuttleengines.go` `Name: "claude"` literal as unread, which I read and fixed under F2.

## Disputed

None.

## Deferred

None.

## Rulings

None.

---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: The proposed bullet read as if `LookupAccount` skips the beams above a task; the bullet says it skips the task's own anchors, so the beams above it and the prime decide.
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

## What changed

- **F1** (`36cdc0929`, `d4048554d`).
  `settleRow`'s decision moved into `decideRow` in `accountrow.go`, which takes the decoded account file and writes nothing.
  `settleRow` stores the decided row and skips the write when the row equals the held one.
  `launchConfigDir` in `accountenv.go` runs `decideRow` with `rowAtLaunch` and `c.accountSetting` and returns the config directory of the row's account.
  It reads the row as it stands when the decision refuses or `claude.yaml` does not load, so a resume refuses where it did before.
  `resumeConfigDir` calls it in place of `rowConfigDir`.
  `resolvedConfigDir` is unchanged, and its comment now says why: it serves a session that already launched.
  `doc.go` and the change description state what the resume probe reads.
  `TestClaude_CarryTranscript` gained a prime row, told `beam.account` 2 and holding the row of account 1.
  It also asserts the account file is byte-identical after the carry and the check.
  `TestClaude_ReadersOfTheRowWriteNothing` now expects the resume probe to resolve a no-row task to its setting's account, and an account with no login to fall back to the row.
  Its first subtest is renamed, since it no longer asserts the default directory for both readers.
- **F2** (`0b20dc5c1`, `d57d11ec1`): `PATTERN-config-layers.md` lists `beam.account` in the rule and carries the exception bullet.
- **F3**: `_lym/landing/summary.md` reads `**Door:** one-way` and `**Blast radius:** hub`; `lym loom validate-description` reports ok.
  The file is under `_lym`, so it has no commit of mine.
- **F4** (`ddba52fd6`): `hold.go`'s `AccountSwitcher` contract reads "A session whose launched account is not recorded records no block."
- **F5** (`36cdc0929`): `TestClaude_CarryTranscriptReadsTheRowSetAccountWrote` is deleted, and `TestClaude_CarryTranscript` seeds its task rows with `engine.SetAccount("2")` after `loginAccounts` for accounts 1 and 2.
- **F6** (`36cdc0929`): `TestCommand` gained `SetLetsAStrandWithNoSlugPastTheSessionRefusal`, and `TestClaude_ShowAccounts` gained `ASettingThatDoesNotResolveIsNamedWithItsError`.
- **F7** (`36cdc0929`): `TestPrepare_SettlesTheRowAtLaunch` gained the prime's auto row on account 2 with no login.
- **F8** (`78136ee5e`): `TestLoadConfig` gained the `"03"` row, and `TestClaude_SwitchAccount` gained the auto row on `default`.
- **F9** (`0ffbef793`): the two spaces before the `gate_hold_factor` comment are back.
- **F10** (`9bdf6df11`): `docs/reference/claude-accounts.md` says a task worktree resolves its row when it is made, or at its first launch when it has none.

## Gate repair

The gate refused the round for a wrapped comment line in `launchConfigDir`'s doc comment in `accountenv.go`.
The comment now breaks at sentence boundaries, one sentence per line, with no change to its meaning.

## Red-checks

Each test was run through `lym gate test` (tier0) with its covered code broken, and failed. The code was then restored, and `git status` showed only the intended changes.

- `TestClaude_CarryTranscript/APrimeWhoseSettingMovedToAnotherAccountIsCarriedIntoTheAccountItsLaunchSettlesTo` failed with `resumeConfigDir` calling `rowConfigDir`.
  The task rows of this test do not discriminate: a row of `{2,2}` names the same directory under either call.
- `TestClaude_ReadersOfTheRowWriteNothing/AWorktreeWithNoRowReadsAsTheDefaultDirectoryAndWritesNoFile` (since renamed) failed with the same break.
- `TestClaude_ShowAccounts/ASettingThatDoesNotResolveIsNamedWithItsError` failed with the "does not resolve" text changed.
- `TestCommand/SetLetsAStrandWithNoSlugPastTheSessionRefusal` failed with `refuseRunSession` refusing every non-empty strand.
- `TestPrepare_SettlesTheRowAtLaunch/ThePrimeRefusesAnAutoRowOnARegisteredNumberWithNoLoginNamingItsDirectory` failed with `resolveSetting`'s auto branch skipping `checkLogin`.
- `TestLoadConfig/an_account_as_text_of_a_number_with_a_leading_zero_is_refused_naming_the_key` failed with the `strconv.Itoa(number) == typed` guard removed.
- `TestClaude_SwitchAccount/AnAutoRowOnDefaultIsUnusableSoItRecordsTheBlockLeavesTheRowAndReportsFalse` failed with the `!row.usable()` guard removed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: `doc.go` and the change description still said a resume probe only reads the row. Fixed.
- fix-consistency, LOW: the first `TestClaude_ReadersOfTheRowWriteNothing` subtest's name no longer matched its assertions. Fixed by renaming it.
- fix-affected-set, LOW: the same stale wording in the `doc.go` and the reference doc. Fixed in `doc.go` and the change description; the reference doc holds no such sentence.
- fix-affected-set, LOW: `resolvedConfigDir` follows the stored row with no comment saying why. Fixed with a comment line.
- fix-proposal, LOW: the PATTERN bullet read as if the beams above a task are skipped. Fixed differently, as F2 records.
- fix-proposal, LOW: an `auto` pick may differ between the carry and the launch. Not fixable, since the pick reads usage records that can change in between; `launchConfigDir`'s comment now says so.
- fix-proposal, LOW: a `claude.yaml` that does not load made the resume refuse where it did not before. Fixed: `launchConfigDir` reads the row as it stands then.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.

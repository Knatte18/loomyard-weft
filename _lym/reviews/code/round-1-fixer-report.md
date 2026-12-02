---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Applied as proposed except the test row's wantEntries: the proposal listed {keep.txt, settings.json} yet pre-creates a regular CLAUDE.md in the account directory, so the row wants {CLAUDE.md, keep.txt, settings.json} and checks CLAUDE.md and keep.txt stay regular files (new wantRegulars field)."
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
  - id: F11
    disposition: fixed
---

## Changes

Commits, in order: F6; F7; F9; then one for F1, F2, F3, F4, F5, F8, F10, F11 (they share files); then one for the self-check findings.

- F1: `RegisterAccount` creates an absent directory, then `linkSharedEntries` links each shared entry `~/.claude` holds and the directory lacks, in a new and an existing directory alike, never replacing an entry.
  Updated the register text in `docs/reference/claude-accounts.md`, the `accountRegisterCmd` Long text, `claudeengine/doc.go` and the Design decisions bullet in `_lym/landing/summary.md`.
  The row is renamed `RegisterLinksOnlyTheAbsentSharedEntriesIntoAnExistingDirectory`.
  Red-checked: with linking skipped for an existing directory, the row fails (`account 2's directory holds [CLAUDE.md keep.txt]; want [... settings.json]` and the missing link).
- F2: a failed link removes a directory this call created and ends the error with a way forward naming `lym claude account register <n>`.
  Not red-checked: no test injects a link failure.
- F3: the `run` argument refusal names a way forward; the existing row still matches by substring.
- F4: the registry read error names the file and a way forward.
- F5: `RegisterAccount` refuses an existing path that is no directory, before it touches the registry.
  New row `RegisterRefusesANumberWhoseAccountPathIsNoDirectory`; red-checked: with the refusal disabled it fails (`the call error = <nil>; want one holding "is no directory"`).
- F6: `SwitchAccount` records no block for a run launched on `default`; the row is renamed `ADefaultRowRecordsNoBlockAndReportsFalse` and requires a zero `BlockedUntil`.
  Red-checked: with the skip removed it fails (`account default blocked until ...; want 0001-01-01`).
- F7: `numberedRetiredAccounts` skips an entry resolving to the default config directory.
  New row `ANumberedDirectoryLinkedToTheDefaultDirectoryRegistersNothing`; red-checked: with the skip disabled it fails (`registered numbers = [4]; want []`).
- F8: four comments reworded to say the machine registers accounts.
- F9: `templateConfig` hoisted in `TestLoadConfig`; the retired-key rows compare against it.
  Red-checked: with one literal field changed, the template row and every retired-key row fail.
- F10: blast radius is `shuttle`; `lym loom validate-description` reports ok.
- F11: `startOperatorSession` returns 1 for a signal-ended child (`max(ExitCode(), 1)`).
  Not red-checked: no test starts a signal-ended child.

Gate repair (own commits): three comment lines in `claudeengine/doc.go` that reached 120 characters or wrapped mid-sentence are split at sentence and clause boundaries.
A second gate pass found the register sentence still wrapped at a comma, so it is now two sentences: it links the shared entries through internal/fslink, and does so in a new and an existing directory alike.

Self-check fixes (own commit): the non-directory refusal separates a stat error from a non-directory; the registry read way forward says to fix the file or remove it to reseed; `docs/reference/claude-accounts.md` and `claudeengine/doc.go` state the migration's default-directory skip and that a `default` run records no block; `internal/boardcli/cli.go` comment reworded.

## Self-check

Lens reports are saved as `round-1-fixer-report.lens-<lens>.md`. All four forks returned a report.

- fix-code-correctness, no findings; one outside-lens nit on the registry way-forward wording — fixed.
- fix-consistency, LOW: `claude-accounts.md` usage-limit text says the limit is recorded for any launched account — fixed.
- fix-consistency, LOW: migration prose in `claude-accounts.md` and `doc.go` omits the default-directory skip — fixed.
- fix-proposal, LOW: the non-directory refusal gives the same text for a stat error such as a permission denial — fixed differently: a stat error other than not-exist returns a read error.
- fix-proposal, LOW: the migration skip compares equal only when `~/.claude` exists, so a dangling link to an absent `~/.claude` still registers — disputed, every fix worse: an existence check breaks the migration of not-yet-created directories (`accountmigrate_test.go`, row `ANumberedDirectoryRegistersItsNumberAndTheRetiredKeysGo`), and a special case for a link to an absent directory covers a state no writer produces.
- fix-affected-set, LOW: `internal/boardcli/cli.go:90` still says "the hub's registered account numbers" — fixed.

## Disputed

- fix-proposal's LOW on `numberedRetiredAccounts`, ground `every fix worse`: the migration registers numbers whose directory does not exist yet, so a Stat or IsDir check would drop them (`internal/shuttleengine/claudeengine/accountmigrate_test.go:61`); the one case left, a dangling link to an absent `~/.claude`, needs a special-case branch for a state no verb produces.

## Deferred

Nothing deferred.

Unverified in F2's fix: whether `lym claude account register` must work on native Windows, where `fslink.CreateFileLink` always refuses a file link.
The change only makes the failure clean; the question needs the run's parent.

## Rulings

None.

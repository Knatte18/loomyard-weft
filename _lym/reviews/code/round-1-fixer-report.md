---
dispositions:
  - id: F1
    disposition: fixed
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
---

## Changes

Commits, in order: `f871dde71` (F2, F4, F5, F7, one group: they share `failurereport.go` and its test), `6a21bf0cd` (F3), `4606516d6` (F6), `fd2f467e3` (F1), `04a00af00` (self-check fixes).

- **F1** (`docs/research/farm-dotnet-live-trial.md`, `docs/research/README.md`): both outcomes now say `dotnet` then failed to load `libcoreclr.so` for want of libunwind, the farm installs `libunwind8` and `libicu-dev` for a .NET caller, and the report names a silent farm run's last error line. `status: open` kept.
- **F2** (`internal/gatecli/failurereport.go`): `errorWord` matches `error:` and `error <code>:` only, so `1 Error(s)` is no match. Doc comment updated. The self-check then added a `fatal error` alternative (see Self-check).
- **F3** (`internal/farmserve/apt_integration_linux_test.go`): a row `ADotnetCallerInstallsItsRuntimeLibraries` in the floor test, which gained `request`, `wantDown` and `wantInstalled` fields; it wants `["jq","libunwind8","libicu-dev"]` and no cause. The test is renamed `TestProvisionInstallsTheLanguagesPackagesAndRefusesAToolStillBelowTheFloor`, since it no longer only refuses.
- **F4** (`internal/gatecli/failurereport.go`): `silent` no longer requires no causes; the `tierFailedRun` doc and the test row (`AFarmRunWithACauseListsTheLastErrorLine`) follow. `internal/gatecli/doc.go` already worded the case without the cause condition, so it is unchanged.
- **F5** (`internal/gatecli/failurereport_test.go`): `TestTierFailedRun` is one table-driven test holding the former module test and the former error-line test, each row with a whole expected `failedRun`.
- **F6**: `dial.go` (`named`, `namedPackages`), `farmserve/doc.go` reworded as proposed. The self-check added the same wording to the twins `dial.go` (`serve` doc), `farmwire/messages.go` and `farmwire/doc.go`.
- **F7**: `unparsed` field doc, `renderFailureReport` doc and `vstestCounter.Unparsed` doc reworded as proposed.

Red-checks (each through `lym gate test`, each shown failing, then restored with `git diff` empty):

- `ADotnetCallerInstallsItsRuntimeLibraries` (tier 1): `provision.go` reverted to `request.Packages`; failed with `installed = ["jq"]; want ["jq" "libunwind8" "libicu-dev"]`.
- `AFarmRunListsTheCompilerErrorNotTheErrorCount` (tier 0): `errorWord` reverted to `(?i)\berror\b`; failed with `1 Error(s)` listed instead of the compiler error.
- `AFarmRunWithACauseListsTheLastErrorLine` (tier 0): the `len(failed.causes) == 0` term restored in `silent`; failed with the error line missing.
- `AFarmRunListsAHostErrorLineWithNoColon` (tier 0): the `fatal error` alternative removed; failed.

Gate repair: the comments lint flagged four comment lines the round added (`dial.go` `named`, `farmserve/doc.go` Hello paragraph, `farmwire/messages.go` `Packages`, `gatecli/failurereport.go` `unparsed`) for wrapped breaks or length.
Each is rewritten as shorter sentences, one per line, in a further commit.

No loosened check: the merged test compares a whole `failedRun` per row, as the old module test did.

## Self-check

- fix-code-correctness, LOW, `dial.go:34` over 120 characters: fixed (split at the semicolon).
- fix-consistency, MEDIUM, `dial.go:34` and `doc.go:153` over 120 characters: fixed (both split).
- fix-consistency, LOW, twins `farmwire/messages.go:55`, `farmwire/doc.go:77`, `dial.go:184` still say "named": fixed (merged with fix-affected-set's LOW on the same sites).
- fix-affected-set, LOW, F6 set missed `dial.go:184` and the two farmwire lines: fixed (duplicate of the line above).
- fix-proposal, MEDIUM, `errorWord` drops colon-less host lines such as `A fatal error occurred.`: fixed with a `\bfatal error\b` alternative and a test row; its other proposal, a lookahead, is unavailable in Go's RE2.
- fix-proposal, LOW, the floor test's name no longer matched its success row: fixed (renamed).
- fix-proposal, LOW, F4 may list an unrelated earlier error line beside a cause: disputed, `every fix worse` (below).
- fix-code-correctness out-of-scope note on the test name: covered by the rename above.

## Disputed

- **fix-proposal LOW on F4** (a silent run with a cause may list an unrelated last error line): ground `every fix worse`. The change F4 asks for exists to show a farm run's log error line when it timed out or was memory-stopped with no test read; any change that withholds the line when a cause exists restores that gap. The line sits under `its output:` after the cause lines, so it never replaces the cause. Evidence: `internal/gatecli/failurereport.go:99`, and the row `AFarmRunWithACauseListsTheLastErrorLine` at `internal/gatecli/failurereport_test.go`.

## Deferred

None.

## Rulings

None.

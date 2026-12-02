---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, fixed as proposed (commit `ae2872b30`, follow-up commit after it):
  - `PATTERN.md:29`: the `PATTERN-github-auth` bullet now lists `lym beam ready` under `beam.pull_request: review` among the verbs that open, reopen, merge or close a pull request, and says `lym beam pr` and `lym beam ready` never merge.
  - `cmd/lym/ghguard_test.go`: the guard the review left unverified exists (`TestPullRequestGuard_OnlyLandingAndTeardown`).
    It allowlists packages by directory, and `internal/beamcli/` was already in `pullRequestImportAllowlist`, so the guard needed no behaviour change.
    The allowlist reason and the import-failure message now name `lym beam ready`.
  - `internal/beamcli/cli.go`: the `lym beam ready` `Long` text had grown to 2164 bytes against the 2000-byte cap that `TestCLIForm_EveryCommand` enforces, which failed the gate.
    Wording was trimmed to 1999 or fewer bytes.
    It dropped "A beam already flagged is reported as such", "`lym beam land` refuses it" for an unflagged beam, and "as a task under review does".
    The package doc in `internal/beamcli/doc.go` still carries the ready and land refusals.
- No test was added or had its assertions changed, so no red-check applies.
  The gate on `./cmd/lym ./internal/beamcli` passed (722 passed, 0 failed), and `./cmd/lym` passed again after the last edit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, the guard's import-failure message at `cmd/lym/ghguard_test.go:154` stayed stale: fixed (follow-up commit).
- fix-consistency, LOW, the test name `OnlyLandingAndTeardown` and its doc were already stale before this fix: not changed. A rename is outside the finding, and the doc comment describes the allowlist, which is unchanged.
- fix-proposal, LOW, same message at `ghguard_test.go:154`: duplicate, fixed.
- fix-proposal, LOW, the `Long` trims dropped two sentences and a clause: not restored, since the 2000-byte cap forces the cut and `doc.go` holds the facts.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

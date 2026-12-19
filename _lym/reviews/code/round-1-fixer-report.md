---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The premise holds, but the proposed `echo SURVI\\VED` would break the subtest on Windows, where Selvage runs pwsh and a backslash is no escape, so the output would read SURVI\\VED. The line is now `echo SURVI$()VED`, whose tails open no quote or parenthesis."
---

## Changes

- **F1, fixed differently** (commit 1626da583): `internal/reedcli/smoke_selvage_keepalive_test.go` types `echo SURVI$()VED` in the survival loop, and the comment above it says why.
  - Not made: the proposed `echo SURVI\VED`.
    The subtest has no Windows branch for this line, and `smokeReapLaunchCmd` in `internal/reedcli/smoke_test.go` shows the Windows side is pwsh.
  - Checked in bash: the line prints `SURVIVED`; the tails `()VED` and `)VED` are syntax errors that leave no continuation prompt.
  - Gate: `lym gate test --guards --tier 2 ./internal/reedcli -- -run '^(TestSmokeSelvage)$'` passed.
  - Unverified: the line's behaviour under pwsh on Windows, since no pwsh is available here.
    It rests on PowerShell expanding a `$()` inside a bareword argument.
  - No assertion changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings

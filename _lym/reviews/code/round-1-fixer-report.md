---
dispositions:
  - id: F1
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1 (fixed as proposed), commit 32dd4d8dd.**
  `TestTierPurity_UntaggedTestsSpawnNothing` (`cmd/lym/tierpurity_test.go`) now calls a new helper, `gitexecRunFunctions`.
  The helper parses `internal/gitexec` and collects every exported, receiverless `Run*` function.
  The guard then fails with `t.Errorf` for each name whose `gitexec.<name>` token is missing from `bannedTokens`.
  The check sits inside the existing guard, so no top-level test was added.
  The guard's doc gained one line describing the check.
  Red-check: with `gitexec.RunWithEnv` deleted from `bannedTokens`, `lym gate test ./cmd/lym -- -run TestTierPurity_UntaggedTestsSpawnNothing` ran the guard, and it failed with `gitexec exports run function RunWithEnv, but bannedTokens has no "gitexec.RunWithEnv" token`.
  With the entry restored, `git diff` showed only the intended change.
- **Self-check finding (fix-proposal, LOW), commit 89ec54b20.**
  `gitexecRunFunctions` now also reads the in-package test files of `internal/gitexec` (package clause `gitexec`) and its exported package-level `var` names.
  A `Run*` test hook or function variable is now covered as well.
  Red-check repeated on the restructured scan: with `gitexec.RunStdin` deleted, the guard ran and failed with `gitexec exports run function RunStdin, but bannedTokens has no "gitexec.RunStdin" token`.
  With the entry restored, `git diff` showed only the intended change.
  Afterwards, `TestTierPurity*` passed at tier 0 (10 passed, 0 failed).

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings; no sets left unchecked.
- fix-proposal, LOW: the scan skipped `Run*` hooks in `export_test.go` and exported `Run*` function variables. Fixed as proposed in commit 89ec54b20.

## Disputed

None.

## Deferred

None.

## Rulings

None.

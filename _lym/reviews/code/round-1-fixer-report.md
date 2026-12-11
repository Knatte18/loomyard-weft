---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The lock, the re-read under it and the lymdirs name are as proposed (lymdirs.ClaudeLoginRenewalDirName under the machine-wide claude-accounts directory, one lock per config directory named by a digest of its path). The test row went into TestClaude_RenewLoginAhead instead of TestClaude_RenewDueLogins: RenewDueLogins checks the tent before it reads any file, so no seam falls between its candidate read and the lock, and a row there could not deterministically make the file renewed after the read and before the lock. RenewLoginAhead calls insideTentCheck exactly between its first read and the lock, so the row stores the other renewer's token there and asserts no command runs."
  - id: F3
    disposition: deferred
    reason: "The request must live where a tented waiter can write and the prime dobby can read, and no such directory exists: the per-user lym state directory, which holds the machine-wide claude-accounts directory, is a guarded path no tented session may write (internal/shuttleengine/tenter.go:325-328, guardedPaths). The run directory is writable from the tent but the dobby has no index of every run's directory across worktrees. Closing it needs the parent to choose the request's location (for example a new never-tracked hub-level directory granted to tented sessions, named in internal/lymdirs and the tenter policy), after which the RenewLogin write and the RenewDueLogins read can be built on F1's lock."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed back-off on the Claude value would never take effect: hubLogins (internal/beamcli/dobbyprime.go:52) builds a new engine through shuttleengines.AccountKeeper on every Renew call, so in-memory state dies with each keep. The back-off is kept instead in a per-account record beside F1's lock under the machine-wide claude-accounts directory, with the proposed schedule (a minute, doubling to an hour, reset on success). The one-account-per-call pick of the earliest-expiring token is as proposed."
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

# Fixer report — code review round 1

## Changes

- **F1, F4, F10** (commit `d12f8782c`, one group: they share `internal/dobbyengine/logins.go` through F4's doc changes).
  - `internal/shuttleengine/claudeengine/loginrenew.go`: new `renewLoginUnderLock` takes a per-config-directory write lock (`lock.AcquireWriteLockWithin`, bounded by `loginRenewalTimeout`), re-reads the credentials file under it, and runs no command when the caller's own test accepts the token there.
    `RenewLogin` passes usable-and-not-the-refused-token, `RenewLoginAhead` passes `replaces`, `RenewDueLogins` passes outlasts-due.
    `RenewDueLogins` now picks only the due account whose token expires first, skips an account inside its back-off, and records the outcome: a failure sets a back-off of a minute doubling to an hour, a success clears it.
  - `internal/lymdirs/dirs.go` and `doc.go`: new `ClaudeLoginRenewalDirName` (`login-renewal`) under the machine-wide Claude account directory.
  - `internal/shuttleengine/accountkeeper.go`, `claudeengine/accountregistry.go`, `dobbyengine/logins.go`: docs follow the one-per-call keep and the new records.
  - `internal/dobbyengine/logins.go`: `keepLogins` carries an account's prior `Noticed` entry over a keep that reads its login end as not known.
  - Tests: `TestClaude_RenewLoginAhead` gains `ATokenARenewalHoldingTheLockStoredIsTakenUpWithNoCommandRun`;
    `TestClaude_RenewDueLogins` gains `OfTwoDueTokensOnlyTheOneExpiringFirstIsRenewed` and `AnAccountWhoseRenewalFailedIsNotRunAgainWithinItsBackoff`;
    `TestKeepLogins` gains a step where A's end reads as not known for one keep.
    The `RenewLogin` and `RenewLoginAhead` test engines now set `stateDir`, so the lock lands in a temp directory.
  - Red-checked, all four in one tier0 run with the code broken (removed the re-read under the lock, the earliest-first check, the back-off skip and the notice carry-over):
    the lock row failed with `Claude Code runs = ["claude …"]; want []`;
    the earliest-first row failed with `runs on accounts [2]; want [1]`;
    the back-off row failed with `second RenewDueLogins() error = … account A [1] was not renewed …; want nil` and `runs on accounts [1 1]; want [1]`;
    the `TestKeepLogins` step failed with `posted "[login] the login of account A runs out in 1d 5h …" … want A not posted again`.
    Each break was restored and checked with `git diff` before the commit.
- **F9** (commit `a783c7a82`): `restartAheadOfLoginExpiry` clears `watch.noticed` and `watch.failedAt` before `recordLoginWatch` after a restart that worked.
  No test added: the finding is not a coverage gap.
- **F7** (commit `a4446c6d0`): the `hubSettingsTable` doc and `internal/boardengine/doc.go` state that the table holds no farm address and no account usage, and that the re-login row alone names the machine's accounts.
- **F5** (commit `2ebde61bc`): `docs/overview.md` names the re-login row and the reworded table rule, adds the login keep to the `internal/dobbyengine/` tree line, and adds a paragraph on the prime dobby's login keep and `[login]` notice after the tenter-policy paragraph.
  The keep's wording follows F4: at most one account a minute, with the back-off.
- **F8** (commit `5001cf501`): `docs/reference/claude-accounts.md` describes the `login:` line of `lym claude account show` and narrows the never-renewed sentence to the usage reader.
- **F6** (`_lym/landing/summary.md`, not committed, since `_lym` records belong to the loop): `**Door:** one-way`, `**Blast radius:** hub`.
  The description also now describes F1's lock, F4's one-per-call keep and back-off, and the new test rows.
  `lym loom validate-description` passes.

Every commit passed `lym loom lint-comments --base ba825d219` first, and the tier0 gate passed over `claudeengine`, `dobbyengine`, `shuttleengine`, `boardengine`, `beamcli` and `lymdirs`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency 1, MEDIUM, `claudeengine/doc.go` RenewDueLogins line stale after F4: fixed (commit `7b80b22c4`).
- fix-code-consistency 2, MEDIUM, `dobbyengine/doc.go` login keep stale after F4 and F10: fixed (commit `441dc9a9d`).
- fix-code-consistency 3, LOW, `dobbyengine/logins.go` header and `keepLogins` doc stale: fixed (commit `441dc9a9d`).
- fix-code-consistency 4, LOW, `beamcli/doc.go:318` stale: fixed (commit `ddd2dc64f`).
- fix-code-consistency 5, LOW, summary bullet still said each due account: fixed in `_lym/landing/summary.md`, validator passes.
- fix-code-consistency 6, LOW, `claudeengine/doc.go:167` never-renewed line: fixed (commit `7b80b22c4`), narrowed to the usage reading.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

- **F3**: the renewal request needs a location that a tented waiter can write and the prime dobby can read.
  The per-user lym state directory is guarded from every tented session (`internal/shuttleengine/tenter.go:325-328`), and the dobby has no index of every run directory.
  The parent must choose and grant such a location, for example a never-tracked hub-level directory named in `internal/lymdirs` and writable under the tenter policy.
  Once that exists, `RenewLogin` can write the request inside a tent and `RenewDueLogins` can serve it under F1's lock.

## Rulings

None reached this round. F2 stays with the parent.

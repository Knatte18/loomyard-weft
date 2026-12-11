---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The tent check sits after the unexpired-token fast path, right before the command would run, not before the fast path. Inside a tent, reading the credentials file still works, so a token that another process or an operator's `lym claude login` renewed still counts and resumes the session. Only running the command, whose result could not be stored, is refused. The fix asked for no test row unless tenting.Inside could be set without t.Setenv. A Claude field `insideTentCheck` (nil asks tenting.Inside) makes that possible, so TestClaude_RenewLogin gained the AnExpiredLoginIsNotRenewedFromInsideATent row."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The token the last renewal counted is recorded as a SHA-256 digest in the run directory (`login-resumed.json`), not in an in-memory map on Claude. The self-check found that F8 seeds `restarted` from the run record, so a Wait re-attached in a new process calls RenewLogin with again set while an in-memory map is empty. RenewLogin then compared against the token read before the command and refused a login the operator had renewed, which is F6's own defect. The record in the run directory survives a re-attach, needs no mutex, and holds no token."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Round 1 fixer-report

All findings this round owns fall in one commit group: they share `loginrenew.go`, `loginrestart.go`, `apierrorretry.go` and the change description.
F2 is class `decision` and is left to the parent.

## Changes

Commit 8abb5a8b2 (`shuttleengine: fix F1, F3, F4, F5, F6, F7, F8 — ...`), then a2fdccee4 for the self-check's findings.

- **F1** (fixed differently, see frontmatter):
  - `RenewLogin` returns an error naming the account's `lym claude login` when `insideTent()` reports true and the command would run.
  - Corrected every text that claimed an unconditional outside-the-tent run: the `loginrenew.go` header, the `RenewLogin` doc, `runAuthStatus` (its doc and its log line), `LoginRenewer.RenewLogin`, the `loginrestart.go` header, `loginRestartLine`'s doc, the restart log line and the `[tenter]` notice text.
  - Also corrected the paragraphs in `internal/shuttleengine/doc.go` and `claudeengine/doc.go`, and the intro and Renewal bullet of `_lym/landing/summary.md`.
- **F3**: `refusedResume` now tests `!(signal.AuthFailed && rs.Tented)`, and its doc says the exception holds for tented sessions only.
  The summary's Design decisions bullet now says sessions outside tenter keep today's handling.
- **F4**: in the load turn's `SessionSignalAPIErrorTurnEnd` case, a tented AuthFailed turn end now calls `noticeLoginNotRenewed(errLoginFailedAtStart)` before the refused-resume check, then falls through to `apiErrorRead`.
  I chose this smaller change over renewing on the start path.
  `shuttleengine/doc.go` and the summary's new Start bullet describe it.
- **F5**: took the fix's second option and added the Design decisions bullet "The orch session is left out" to the summary.
- **F6** (fixed differently, see frontmatter):
  - With again set, an unexpired token whose digest differs from the recorded one counts as renewed without the command.
  - The post-command comparison uses the recorded digest, falling back to the token read before the command when none is recorded.
  - Every nil return records the token's digest. Neither the token nor the digest reaches a log or an error.
  - Added the row `ALoginRefusedAgainCountsAsRenewedByATokenOtherThanTheOneTheRestartResumedOn`. The first renewal runs through a separate engine, so the row also pins that the record outlives the engine.
- **F7**:
  - `loginWatch.failedAt` records when a renewal failed, or when its restart did not begin.
  - `retryAPIError` runs `restartAfterLoginFailure` only when `renewalDue` reports that `tentingCheckEvery` has passed, and it clears `authFailed` only once the restart is handled.
  - Updated the docs (`apierrorretry.go`, `doc.go`, summary).
  - The row `AFailedLoginWhoseRenewalFailsKeepsTheSessionRunningAndNoticesItOnce` is now `...RetriesOncePerIntervalAndNoticesItOnce`.
    Its timeout went from 2 min to 75 s and its expected RenewLogin count from 2 to 3: the first attempt, then retries at 30 s and 60 s.
    It now keeps the tenting switch on, as the repeat-failure row does, so the restart for a change of the tenting switch does not end the session during the retries.
    The change asserts new behaviour exactly and loosens nothing.
- **F8**: added `RunState.LoginRestartedAt` and `LoginNoticedAt`.
  - `recordLoginWatch` writes them where `restarted` and `noticed` change: the restart, the clean turn end that clears it, the notice (before it is sent) and the renewal that ends an episode.
  - Wait seeds `loginWatch` from them.
  - The review named `run.updateRecord`, which does not exist. After the self-check, the write goes through `updateRelaunchRecord`, the run's locked read-modify-write, which leaves a terminal record alone.

Gate: `lym gate test ./internal/shuttleengine ./internal/shuttleengine/claudeengine` passed after each commit (2887 passed, 0 failed).
The comment lint, `go vet` on both packages and `lym loom validate-description` pass.

Red-checks, each run through the gate with the one test selected, then restored. `git status` showed a clean tree afterwards.
- `TestClaude_RenewLogin/AnExpiredLoginIsNotRenewedFromInsideATent`: with the tent check disabled, it failed with "RenewLogin(again false) error = <nil>; want an error true".
- `TestClaude_RenewLogin/ALoginRefusedAgainCountsAsRenewedByATokenOtherThanTheOneTheRestartResumedOn`:
  - With the fast path reduced to `!again`, it failed because Claude Code ran once where none was wanted.
  - After the move to the run-directory record, with `readResumedLogin` forced to report none, it failed with "the provider refused the login ... again".
- `TestWait_UsageLimitSwitchRelaunchesInTheRun/AFailedLoginWhoseRenewalFailsKeepsTheSessionRunningRetriesOncePerIntervalAndNoticesItOnce`: with `renewalDue` always true, it failed with "RenewLogin calls = 77; want ... 3".

## Self-check

- fix-code-correctness, MEDIUM: F8's persisted `restarted` plus F6's in-memory map refuses an operator-renewed login after a re-attach in a new process.
  Fixed differently: the token digest now lives in the run directory, not the proposed fingerprint beside `LoginRestartedAt`, because claudeengine owns the token comparison (a2fdccee4).
- fix-code-correctness, LOW, and fix-proposal, MEDIUM (one finding): a declined relaunch was retried on every tick.
  Fixed as proposed: the declined branch sets `failedAt` (a2fdccee4).
- fix-proposal, LOW: `recordLoginWatch` wrote the in-memory record blindly and could overwrite a stopped record.
  Fixed as proposed: it now writes through `updateRelaunchRecord` (a2fdccee4).
- fix-code-consistency, LOW: the `Runner.RefusedResume` doc lacked the tented AuthFailed exception.
  Fixed as proposed (a2fdccee4).
- fix-code-consistency, LOW: the `claudeengine.go` file header calls the other methods pure functions. Disputed (see below).

## Disputed

- fix-code-consistency, LOW (`claudeengine.go` header), ground `premise false`.
  This round did not make the header stale; it was already false before this round.
  The original change's `RenewLogin` already ran a process (`runAuthStatus`, `exec.CommandContext` at `internal/shuttleengine/claudeengine/loginrenew.go`, present at b88e1b881) and read the account files.
  After the self-check, this round adds no shared in-memory state to the engine; it adds only a read of the process's tent mark.

## Deferred

None.

## Rulings

None reached this round.

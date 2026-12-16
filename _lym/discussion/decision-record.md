## Goal

```markdown
After a network drop on 2026-12-16 every run step, every pusher, sync, the dobby's Bolt pull and `lym beam start` stood for up to an hour.

Cause: `hostwait.Gate.Wait` (internal/hostwait/hostwait.go) sleeps out the machine-wide wait on github.com, which each network failure doubles up to `LongestWait`, 30 minutes. `fabricengine.lsRemoteOnce` reaches it through `gitrepo.Repo.ListRemote` → `gitexec.awaitHost` with a nil limit, while its caller (`battencli.reconcileRun` → `ReconcileOrigin`) holds the common `.git/lym-remote-refs.lock`; every other caller of `HoldRemoteRefs` queues behind that flock with no limit. Once the network was back no call reached the host while all slept, so nothing cleared the wait, and the machine waited out a full 30 minutes of a network that worked.

Idea:
- Probe the host with one short call before sleeping a standing wait, and clear the wait when the probe succeeds.
- Never sleep a host wait while holding the remote-refs lock: wait first, then take the lock.
- Give every wait a limit, so a call returns an error the caller can report instead of hanging.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 2)
  - no-test-for-lock-ordering (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-7a2edc -->
- Ruled by arbiter on 2026-12-16, on finding F1, at round 1 at Code-Bouncer of run ls-remote-hang-holds-refs-lock: Accept the gap (option a). HoldRemoteRefs keeps its unbounded lock.AcquireWriteLock wait. Because no holder sleeps a host wait under the lock, each holder's time is bounded by remoteDeadline, the stall bound, the one-probe refusal and the reconcile's RetryBound. The change description's design decision stands, and the fixer changes no code for F1.
<!-- /lym:ruling arbiter-r1-7a2edc -->

<!-- lym:ruling arbiter-r1-45fa13 -->
- Ruled by arbiter on 2026-12-16, on finding F2, at round 1 at Code-Bouncer of run ls-remote-hang-holds-refs-lock: In scope (option b). Add a tier-1 assertion or row to an existing HoldRemoteRefs test in internal/gitrepo/remoterefslock_integration_test.go. Give origin a network URL with a standing host wait, and use a fake gate whose Sleep records whether the remote-refs lock is free and a fake probe that returns false. Assert that the wait is slept before the lock is taken, with the lock free during the fake Sleep, and that a remote call made under the held lock returns the host-wait *GitError without sleeping. To reach the host-gate and probe setters from internal/gitrepo tests: they set gitexec's own unexported state, so no kit under internal/testkit can hold them. Under PATTERN-test-only-code they become exported test seams in a gitexec production file, like gitrepo's SetRemoteRefsWaitHook, and each takes an allowlist entry in the test-only-code guard that names the tests using it. export_test.go may keep thin wrappers that call them.
<!-- /lym:ruling arbiter-r1-45fa13 -->

<!-- lym:ruling arbiter-r2-46c196 -->
- Ruled by arbiter on 2026-12-16, on finding F1, at round 2 at Code-Bouncer of run ls-remote-hang-holds-refs-lock: Accept the gap, as ruling arbiter-r1-7a2edc already does: HoldRemoteRefs keeps its unbounded lock.AcquireWriteLock wait, since no holder sleeps a host wait under the lock and each holder's remote calls are bounded by their own deadlines. No code change and no follow-up.
<!-- /lym:ruling arbiter-r2-46c196 -->

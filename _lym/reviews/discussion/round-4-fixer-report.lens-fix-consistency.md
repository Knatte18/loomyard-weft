```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked whether the round-4 changes agree with the text around them and whether any change left its twin elsewhere unchanged.

- **MEDIUM**, Constraints, non-root mode: the sentence "A test starts it in an unprivileged user and mount namespace mapped to the test's uid, through the `CLONE_NEWUSER` and `CLONE_NEWNS` clone flags, where it mounts the RAM root's tmpfs for real" does not agree with the start-script sentence a few lines below it.
  The non-root server no longer skips the tmpfs mount. It now depends on a test starting it inside a user and mount namespace.
  The start-script sentence ("a test runs it as the current user, without the `wsl` prefix") was left unchanged. The D2 tier1 criteria start the server through that script (fetch, probe, exec, second start, handoff), so nothing puts that server in such a namespace, and its RAM-root mount fails.
  Evidence: the Constraints start-script sentence and both D2 `tier1` criteria in Acceptance criteria, neither touched this round.
  Fix: say the D2 tests run the start script itself inside the unprivileged user and mount namespace.
- **LOW**, D11, the new sentence "The seccomp filter keeps it at 1 …": its twin in the `support-log.md` Question ledger was left as it was.
  The ledger still answers "How are crash dumps kept off Windows?" with only "`RLIMIT_CORE` 1, which the kernel honours for a piped dump (D11)".
  It does not say that the filter stops a run from lowering the limit to 0, which is the case the F50 fix closes.
  Evidence: `_lym/discussion/support-log.md` Question ledger, the crash-dump line.

I made no further tool calls.

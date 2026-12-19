```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: I challenged the proposals the fixer carried out as written (F2, F4, F5, F6, F7, F8, F9, F10, F11, F12, F13), along with the D2 text written for F3 that F9's rows depend on.

1. **MEDIUM**: the D4 root bullet (F2) says "so a plain `fakeEngine` keeps every capability absent".
   This is false today. `fakeEngine` declares `AuditForks` and `AuditForksIncremental`, so it already satisfies the opt-in `ForkAuditor` capability (`internal/shuttleengine/engine.go:243-250`). Production asserts that capability by type at `internal/shuttleengine/wait.go:2067` (`run.engine.(ForkAuditor)`).
   As written, the rule either leaves the fork-audit-absent branch unreachable or makes the plan strip those methods out of `fakeEngine`, which the record never says.
   The clause should say the rig moves every opt-in capability `fakeEngine` holds today, `ForkAuditor` included, into a wrapper. Otherwise it should name `ForkAuditor` as the one capability the plain fake keeps.

2. **MEDIUM**: the D2 codexengine sandbox bullet together with D5's codexengine `tier1` bullet (F9): "the mapping of the context error, the exec error and the output … moves", and "only the mapping of an exit status the exec already returned becomes `tier0` rows".
   A `tier0` row cannot build the fact this describes. A row needs an `*exec.ExitError` with exit code 1, and that type wraps an `*os.ProcessState` whose fields are unexported. Its `ExitCode()` gives -1 on a nil state.
   The mapping reads `errors.As(err, &exitErr)` and `exitErr.ExitCode() < 0` (`internal/shuttleengine/codexengine/sandbox.go:47-48`). So a fact struct that holds "the exec error" can't be filled for the cannot-start row without running a process.
   The fact struct must carry plain values instead: whether the context ended, whether the error is an exit error, the exit code and the output. Without that, D2's move has no `tier0` row it can build.

3. **MEDIUM**: the D5 `claudeengine` `tier1` bullet, the D5 process-count criterion (F8) and "replacing the hook, plugin-hook, status-line and env-file tests".
   The proposal accepts that the plugin-hook kind moves into an `execkit` table and only adjusts the process count. But `TestRunPluginHook` (`internal/shuttleengine/claudeengine/pluginhook_integration_test.go:28`, which calls `RunPluginHook` at :68) tests the production runner. That runner ends the command and its forked processes when `run.Timeout` passes, and it wraps a non-zero exit with the trimmed standard error (`internal/shuttleengine/claudeengine/pluginhook.go:190-196`).
   An `execkit` row running the rendered command under `sh` never reaches `RunPluginHook`, so its timeout and error rules lose their only test.
   The plugin-hook kind's rows should keep driving `RunPluginHook`, which excludes them from the `execkit` count on their own terms. As written, the criterion lets the run swap them onto `execkit`.

4. **MEDIUM**: the D6 Kept bullet (F4): "A case that guards something critical … keeps a row even when it did not break before."
   The bullet makes a row mandatory, where the test-economy rule only allows one ("gets a test or a row of its own only when it broke before or guards something critical").
   Here is the case: a critical rule that a kept flow already asserts, over the same branch, is deletable under D6's first Deleted bullet. The new Kept bullet still forces a row for it, which gives two tests of one behaviour and breaks "no two tests cover the same behaviour".
   The bullet should read: keeps a row, or stays asserted by a kept row or flow that covers it as D6 defines, even when it did not break before.

5. **LOW**: the D6 recording bullet (F6): "When a deleted test is the only reader of a recording, the row or flow that takes its rule reads that recording."
   Some deleted tests have no rule that moves anywhere: a wording pin, a re-check of a lower package's answer, or a past finding with no kept break.
   When such a test is the only reader of a recording, no row takes its rule. The recording is then left unread, against the same bullet's "each still read by a `tier0` test".
   The bullet should say what happens then: either the recording goes with the test, or a kept row reads it.

No throwaway repositories were created.

Calls made:
- grep of the `fakeEngine` method receivers in `fakes_test.go` and the capability interfaces: my context did not list the fake's method set (the first awk output was garbled).
- A second grep of the `fakeEngine` method names and the interface heads: needed to see the names clearly.
- grep of `ForkAuditor` and its type assertion: needed to confirm `AuditForks` is an opt-in capability that production asserts.

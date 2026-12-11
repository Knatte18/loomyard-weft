```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set (read-only).

Sets left unchecked: none. F5 is not the fixer's.

1. **MEDIUM**: the restart claim in `_lym/landing/summary.md` and the `TentingChanged` doc in `internal/shuttleengine/tentingrestart.go`.
   The summary says "A restart of a running session into tenter probes every guarded path before it stops anything", and the doc keeps "Nothing is then stopped for a restart that would be refused."
   Neither bound holds in two cases:
   - The restart launches "under the account the worktree now resolves to" (`relaunchUnderAccount` doc, `accountrelaunch.go:230`). The pre-stop probe uses the account paths of the previous launch (`state.GuardedPaths`), so a changed account is first probed after the stop.
   - A record written without `guardedPaths` probes lym's own paths only.

2. **LOW**: the `restartOnTentingChange` doc, `internal/shuttleengine/tentingrestart.go:85-86`, was left unchanged.
   It still says only "a refusal leaves the session running as it is".
   F2's `fix` names this doc among those that must state that a refusal or a writable guarded path leaves the session running. `TentingChanged`, `tenterAcceptsRestart` and `doc.go` do.

3. **LOW**: the twin of the same sentence in `internal/orchengine/doc.go` (about line 262).
   It says "A move into tenter that tenter refuses comes back as a failed comparison".
   A writable recorded account path now also comes back that way from `Session.TentingChanged`.

Tool calls:
- Grep for `ProgramPaths`, worktree-config, settings/credentials and guarded-path mentions: my context lacked the repo-wide set.
- Grep for `Tented` writers, plus slices of `orchengine/doc.go` and `restart.go`: my context lacked the orch consumer.
- Grep for old check-line and `Check` caller mentions: my context lacked the F4 and F7 sets.

No throwaway repositories created.

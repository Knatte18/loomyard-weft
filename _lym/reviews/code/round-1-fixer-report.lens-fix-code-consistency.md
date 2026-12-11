```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its sibling callers, tests, docs and cross-references (fix-code-consistency lens).

Unchecked sets: none. I reran the searches behind F1 (texts claiming the renewal runs outside the tent), F3 (callers of `refusedResume`) and F8 (sites that reset `restarted` and `noticed`).

**LOW: `Runner.RefusedResume` doc was not updated with `refusedResume`**
- **Changed text:** the `refusedResume` doc and condition at `internal/shuttleengine/apierrorretry.go:178-182`.
- **Issue:** the fix now says a tented session's AuthFailed turn end is never a refused resume. Its exported twin `Runner.RefusedResume` (`internal/shuttleengine/session.go:287-293`) returns `refusedResume(...)` at `session.go:331`. Its doc still lists only the copied-transcript, first-turn-end and no-usage-limit conditions.
- **Why it matters:** the orch's `restartOnTurnEnd` asks this method. A reader of its contract cannot tell that a tented orch's failed login answers false, which is the behaviour behind the F5 bullet the fix added to the summary.

**LOW: `claudeengine.go` file header no longer matches the type**
- **Changed text:** the new `resumedLogins *resumedLoginTokens` and `insideTentCheck` fields in `internal/shuttleengine/claudeengine/claudeengine.go`.
- **Issue:** the header says every other method "is a pure function of its arguments, those settles and that clock". `RenewLogin` now reads and writes a shared token set that persists across calls, and it reads the process environment through `tenting.Inside()`. The header was left as it was.

Everything else agrees with the change set:
- **F1:** every login-renewal text that says "outside every tent" now states it as a condition (`doc.go:97`, `loginrestart.go:3`, `loginrestart.go:20`, `loginrenew.go:1`, `loginrenew.go:72`).
- **F3:** all four `refusedResume` callers take the new condition through the shared function, and the call at `loadturn.go:351` builds its signal with no AuthFailed set, so it is unaffected.
- **F8:** each reset of `restarted` or `noticed` is followed by `recordLoginWatch`.
- **Summary:** the Tests section still matches the renamed row.

Throwaway repositories created: none.

Tool calls:
- A grep for the "outside the tent" texts and for the `refusedResume` callers and `loginWatch` reset sites across the packages: my context held only the files the fixer read, not every member of those sets.
- A grep for `RunState` field-enumeration sites, plus the `Runner.RefusedResume` doc at `session.go:280-295`: my context showed `session.go` only from line 287 on and held no sweep of the record's other readers.

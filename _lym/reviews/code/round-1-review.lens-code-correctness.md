```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the functions, branches and error paths the diff changes.

**Cases run**

1. `Run.finalize`, death-cause block (`internal/shuttleengine/wait.go:2034`): all correct.
   - States `[busy, stall(api-error, "overloaded"), dead]`, outcome died, not stopped: `DeathCause` is "api-error" and `APIError` is "overloaded".
   - Nil states, or only a dead state: `stalled` is false and both fields stay empty.
   - Stalled but stopped: both stay empty, as before.
   - Stalled with outcome timeout or done: the condition fails and both stay empty. The stall is now computed for every outcome, but that call is pure.
2. `Run.Wait`, direct call to `restartOnTentingChange` (`wait.go:449`): correct.
   - Finished: returns its Result and error.
   - Not finished: the removed wrapper also dropped the first call's values and went on, so the flow is the same without the second step.
   - On a failed switch read, a busy session or a declined relaunch, it returns `finished=false` and the loop goes on to `retryAPIError`.
3. `relaunchSpec` (`accountrelaunch.go:380`): correct.
   - `relaunchLogin` with a session sets the resume id, `loginRestartLine` and the skipped load turn.
   - An empty `SessionID` returns the error.
   - `relaunchContinue` reaches the default line. `relaunchLoginAhead` was the last iota value, so no other constant shifted.
4. `restartAfterLoginFailure` and `loginWatch` (`loginrestart.go:39-97`): body unchanged, all correct.
   - Renewal error: `failedAt` is set, one notice is sent and the turn end is left unhandled.
   - Declined relaunch: `failedAt` is set and the watch is recorded.
   - Success: `restarted` is recorded and the readers are reseeded.
   - The removed fields `nextAheadCheck` and `aheadFailures` had no reader on this path.
5. `rememberHeldLogin` (`loginrenew.go:92`): correct.
   - It writes the digest alone. `state.WriteJSON` keeps a leftover `expiresAt` from an older record, and nothing reads it now.
   - A failed write is logged at Warn, as before.
6. `recordLaunchLogin` (`loginrenew.go:104`): correct.
   - Confined launch: `loginDir()` is `LoginDir`, so the real token's digest is recorded.
   - Empty `LoginDir`: it falls back to `ConfigDir`.
   - Unreadable file: the old record is removed and a missing one is tolerated.
7. `renewalAccount` (`loginrenew.go:119`): correct.
   - An unreadable record gives a wrapped error. A missing record or an empty `ConfigDir` is refused with the way forward.
   - An empty `Account` renders `<account>`.
8. `RenewLogin` (`loginrenew.go:145`): all correct.
   - Unexpired token, `again=false`: recorded, with no command run.
   - `again=true`, held digest equal to the file's: the command runs, and an unchanged token gives an error.
   - `again=true`, no held record: the token read before the command is taken as the refused one.
   - Expired token replaced by another renewer before the lock: no command runs and the new token is recorded.
   - Inside a tent with an expired token: refused before the binary is resolved.
9. `judgeDiedError` (`bouncerdied.go:15`): correct.
   - Not started, with and without a start error: wraps `NotStartedCause()`.
   - Died after starting: wraps `ErrAgentDied`.
   - An unknown `DeathCause`, such as "login-replaced" from an older process: falls to plain `ErrAgentDied`.
10. `diedError` (`multillm.go:239`): correct.
    - Empty or unknown cause: `ErrAgentDied`.
    - `api-error` with empty text, and with text: both wrap `ErrAgentDied` and `ErrAgentDiedOnAPIError`.
11. Test seam `storedLate` in `TestClaude_RenewLogin` (`loginrenew_test.go`): correct. The write happens inside `insideTent()`, after the first read and before the lock, so the row reaches the re-read under the lock and expects zero runs.

The five changed packages pass `go vet`, test files included. I ran no tests.

**Findings**

None.

**Tool calls**

1. Grep of `loginDir()`, the `Confined` setters and `state.WriteJSON`: my context had their calls but not their definitions, which cases 5 and 6 needed.
2. `go vet` on the five changed packages: my context had no compile result for leftover references or imports.

No throwaway repository was created.

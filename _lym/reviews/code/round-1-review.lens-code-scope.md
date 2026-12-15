```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to a goal point of the board entry and back.

**Decisions** (goal points under `## Goal`; the record has no `Added after Discussion` entries and no `## Rulings`)
- G1: remove `DeathCauseLoginReplaced`, `ErrAgentDiedOnLoginReplaced`, `LoginFileReader`, `Run.endedOnLoginReplaced` and `tenting.EndedOnReplacedPath`.
- G2: remove the wraps of `ErrAgentDiedOnLoginReplaced` in `bouncerdied.go` and `multillm.go`.
- G3: remove `restartAheadOfLoginExpiry`. `RenewDueLogins` keeps the renewal of the real login ahead of expiry.
- G4: `restartAfterLoginFailure` may stay alone.

**Changes to decisions**
1. `shuttleengine/loginreplaced.go` deleted: G1.
2. `tenting/replacedline.go` deleted, with its `withoutSpace` helper and the package doc line: G1. The helper and the doc line are forced.
3. `Run.deathCause` folded into `finalize` in `wait.go`, with the `Result.DeathCause` comment: forced by 1. The API-error stall branch and the stopped-run exclusion are kept.
4. `Claude.LoginFile` and its interface assertion removed: forced by 1, since it implemented only `LoginFileReader`.
5. `bouncerdied.go` and `multillm.go` cases and comments, and the `shedadapters/doc.go` lines: G2.
6. `restartAheadOfLoginExpiry`, `loginRenewAhead`, `loginAheadLine`, `nextAheadCheck` and `aheadFailures` removed from `loginrestart.go`: G3.
7. `restartIdleSession` removed, with `Wait` calling `restartOnTentingChange` directly: forced by 6, since the wrapper then held one call.
8. `relaunchLoginAhead` removed from `accountrelaunch.go`: forced by 6.
9. `HeldLoginExpiry` and `RenewLoginAhead` removed from `LoginRenewer` and `Claude`: forced by 6, their one caller.
10. `heldLogin.ExpiresAt`, the `confined` parameter of `rememberHeldLogin` and the `confined` result of `renewalAccount` removed: forced by 9, since the expiry's only reader is gone. The digest stays, because `RenewLogin` reads it.
11. Doc and comment edits in `shuttleengine/doc.go`, `claudeengine/doc.go`, the `loginrestart.go` and `loginrenew.go` headers, `dobbyengine/doc.go` and `dobbyengine/logins.go`: forced by 1, 6 and 9. The two dobby comments described the run-side restart ahead of expiry, or the pickup of the kept token by a waiting run.
12. Test rows, fakes and `TestClaude_RenewLoginAhead` removed, and the `tentaccount_test.go` message reworded: forced by 1, 5, 6, 9 and 10. The three `Loosened-Check:` trailers on each commit name them.
13. `storedLate` row added to `TestClaude_RenewLogin`: forced by 12. It keeps the coverage of the re-read under the lock, which `RenewLogin` still relies on.

No change traces to none.

**Decisions to changes**
- G1: changes 1, 2, 3 and 4, with 11 and 12. The repository search in the inherited context finds no remaining reference to any listed name.
- G2: change 5, with 12.
- G3: changes 6 to 10, with 11 to 13. `RenewDueLogins` and the dobby's `keepLogins` logic are untouched.
- G4: `restartAfterLoginFailure` has no changed line in the diff, and `retryAPIError` still calls it (`internal/shuttleengine/apierrorretry.go:128`).

**Findings:** none. Every change is asked for or forced, and every goal point is built.

**Tool calls:** none.

**Throwaway repositories:** none created.

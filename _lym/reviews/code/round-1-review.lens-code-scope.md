```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the board entry's goal points, and report changes that trace to no goal point and goal points that no change builds.

**Decisions** (the board entry's `## Goal` → `## The change`; the record has no `Added after Discussion` entries):
- **G1.** An idle tented session within about 15 minutes of `expiresAt` gets its login renewed outside the tent through Claude Code, and is resumed the way the tenting-switch restart resumes it.
- **G2.** A process outside every tent, such as the dobby, runs the renewal for a run whose waiting process is tented. This covers both the renewal ahead of expiry and the renewal after an authentication failure.
- **G3a.** The time left until `refreshTokenExpiresAt`, per account letter, shows in `lym claude account`.
- **G3b.** The same shows in the Bolt README's Settings section, beside the account settings.
- **G3c.** The orch gets one notice per account with less than two days left, naming `lym claude login`.
- **G4.** A credentials file that does not read, or lacks the field, shows as unknown, never as expired.

**Per change:**
- **C1. Held-token record.** `login-resumed.json` becomes `login-held.json`, with the token's expiry, written by `recordLaunchLogin` from `Prepare`.
  - Traces to: forced by C2 and C3, which read it. Serves G1.
- **C2. Restart ahead of expiry.** `restartAheadOfLoginExpiry`, `restartIdleSession`, `relaunchLoginAhead`, `loginAheadLine`, the two new `LoginRenewer` methods, and the Wait call site.
  - Traces to: G1.
- **C3. Claude-side renewal ahead.** `Claude.HeldLoginExpiry` and `Claude.RenewLoginAhead`, which take up a stored token from inside a tent.
  - Traces to: G1, and G2 for the ahead leg.
- **C4. Dobby renewal.** The `LoginKeeper` interface, `Claude.RenewDueLogins`, the renew half of `dobbyengine.keepLogins`, and `beamcli.hubLogins` with its wiring in `dobbydeps.go`.
  - Traces to: G2.
- **C5. Login end in the account views.** `AccountUsage.LoginEndsAt` and `LoginStep`, `loginstanding.go`, the `login:` line in `ShowAccounts`, and the field in `AccountOverview`.
  - Traces to: G3a and G4.
- **C6. README row.** The `Re-login` row in `hubSettingsTable` and `hubgeom.readAccountLogins`.
  - Traces to: G3b and G4. The row sits in the Settings section's hub table, under the beams table that holds the Account columns (`beammodes.go:196,227,290`).
- **C7. Orch notice.** `loginNoticeLine`, the notice half of `keepLogins`, and `LoginsState` in the dobby state record.
  - Traces to: G3c. Also noticing an account that already ran out stays within "less than two days left".
- **C8. Docs and import allowance.** The `doc.go` updates in beamcli, boardengine, dobbyengine, hubgeom, shuttleengine and claudeengine; the file headers; the `durfmt` line in dobbyengine's seam allowance.
  - Traces to: forced by C1–C7.
- **C9. Tests.** The new rows in `accountrelaunch_test.go`, `loginrenew_test.go`, `accountverbs_test.go` and `logins_test.go`.
  - Traces to: forced by C2–C7.

**Per decision:**
- G1: C1, C2, C3.
- G2: C3 and C4 for the ahead-of-expiry leg. Only partly built for the after-failure leg (finding 1).
- G3a: C5.
- G3b: C6.
- G3c: C7.
- G4: C5 and C6.

No change traces to nothing. No `Pattern-Departure:` trailer is present.

**Findings**

1. **MEDIUM, class `scope`**
   - **Location:** `internal/shuttleengine/claudeengine/loginrenew.go`, `RenewDueLogins`, and `internal/dobbyengine/logins.go`, `keepLogins`.
   - **Summary:** G2 asks the process outside every tent to run "the renewal after an authentication failure" for a run whose waiting process is tented. The diff builds only a renewal timed by expiry. The dobby renews an account only when its file token expires before now+15m, so a tented run whose login fails on a token not near its expiry gets no outside renewal. The tented waiter then has only `RenewLogin`'s from-inside path. The after-failure leg is covered only when the failure coincides with the expiry window.
   - **Evidence:**
     - diff 006, `loginrenew.go`: `if err != nil || before.expiresAt.IsZero() || before.expiresAt.After(due) { continue }` (diff line 451).
     - diff 003, `logins.go`: `renewErr = keep.Renew(now.Add(loginRenewAhead))` (diff line 90).
     - Nothing in the diff connects a run's failed login to the dobby's keep.

Tool calls:
- One grep of `internal/boardengine/*.go` for the README Settings section and its account settings. My context lacked where the account settings sit in the README, which I needed to judge G3b's "beside the account settings".

I created no throwaway repositories.

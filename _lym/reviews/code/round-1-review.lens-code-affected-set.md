```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** I traced each changed signature, output, file shape and behaviour to what reads, calls, asserts or documents it.

**Changes and the sets they reach**

1. **`LoginRenewer` gains `HeldLoginExpiry` and `RenewLoginAhead`.**
   - Implementers: `Claude` (`loginrenew.go`) and `switchFakeEngine` (`accountrelaunch_test.go:188`). No other implementer exists.
   - Doc: `shuttleengine/doc.go:96` is still accurate.
   - Covered.
2. **New `LoginKeeper` / `RenewDueLogins`.**
   - Implementer: `Claude`. Caller: `beamcli/dobbyprime.go` `hubLogins`.
   - Docs: `beamcli/doc.go` and `claudeengine/doc.go` are updated.
   - Covered.
3. **`login-resumed.json` becomes `login-held.json`, gaining `expiresAt`.**
   - No other reference in code or docs. Writers are `rememberHeldLogin` and `recordLaunchLogin`; the reader is `readHeldLogin`.
   - A run already under way when the binary changes reads no record and falls back to the file's token as the refused one, which is the existing `!refusedKnown` path.
   - Covered.
4. **`AccountUsage` gains `LoginEndsAt` and `LoginStep`; `AccountOverview` and `ShowAccounts` output gain a `login:` line.**
   - Tests: `accountverbs_test.go` is updated, and commit e22770c updates the no-row reports.
   - User doc: `docs/reference/claude-accounts.md:338-346` lists what `lym claude account show` prints and is not updated. **Not covered.**
5. **README hub settings table gains a `Re-login` row.**
   - Code docs: the `hubSettingsTable` doc comment and `boardengine/doc.go` are updated, but both keep the rationale that the table holds no per-machine data.
   - User doc: `docs/overview.md:536-541` lists the table's rows and says it holds no account data. It is not updated. **Not covered.**
   - Tests: none, and none are needed for output only a human reads.
6. **New prime dobby step `keepLogins`, with `State.Logins`, `Deps.Logins` and the `[login]` notice.**
   - `dobbyengine/doc.go` and `loop.go` are updated, and the seam allow-list adds `durfmt`.
   - The state rewrite goes through `UpdateState`, which uses `internal/state`, so `PATTERN-tolerant-records` holds.
   - User doc: `docs/overview.md:307` lists the prime dobby's duties and `:1006-1007` describes its once-a-minute tenter-policy read. Neither is updated with the login keep. **Not covered.**
7. **Idle-session restart ahead of expiry: `restartIdleSession`, `relaunchLoginAhead`, `loginAheadLine`.**
   - The call site in `wait.go` and the `relaunchSpec` switch are updated; `shuttleengine/doc.go` is updated.
   - Covered.
8. **`runAuthStatus` is now reached from periodic loops**: the dobby keep about every minute per due account, and each waiter every `tentingCheckEvery`.
   - The spawn log level is unchanged. See finding F4.
9. **Commit trailers.**
   - The two `Loosened-Check:` trailers on f8e83507e name rows added in 05df6fb17, inside the range. They do not exist at the base, so no loosening applies and the trailers are harmless.
   - The range has no `Pattern-Departure:` trailers.
   - No `Root-Cause:` trailer is required, since the entry is an enhancement, not a bug fix.
10. **Declared PATTERN changes:** the directive declares none, so there is nothing to check.

**Findings**

- **F1 — MEDIUM, consistency.** `docs/overview.md:536-541`
  - The README Settings description still lists the table's rows as gate slots, farm, intake, default recipe and profiles, without the new `Re-login` row.
  - It also says the table holds no account usage because the README may be pushed to a public remote, while the diff adds per-machine account names and login ends to that table.
  - Evidence: `docs/overview.md:539-541`; diff `boardengine/beammodes.go` `{loginLabel, b.loginsText()}`.
- **F2 — LOW, consistency.** `docs/reference/claude-accounts.md:338-346`
  - The description of `lym claude account show` lists each account's directory, admission, refusal end, windows and active sessions. It omits the new `login:` line (time left, ran out with its step, or not known).
  - `:369`'s line that "The token is never renewed" now reads against lym renewing tokens through the dobby keep and the ahead renewal. It was written about the usage reader only.
  - Evidence: `claude-accounts.md:338-346, 369`; diff `accountverbs.go` `lines = append(lines, "  login: "+loginStandingText(shown, now))`.
- **F3 — LOW, consistency.** `internal/boardengine/beammodes.go` `hubSettingsTable` doc comment and `internal/boardengine/doc.go:100-103`
  - Each keeps "It holds no farm address and no account usage: they describe one machine, and the README is pushed to the Bolt remote, which may be public", directly beside the added sentence saying the last row names this machine's accounts and their login ends.
  - The comment now contradicts the row it documents. The summary admits the rule is broken but the comment does not.
  - Evidence: diff 002 lines 45-49 and 100-103.
- **F4 — LOW, design.** `internal/shuttleengine/claudeengine/loginrenew.go` `runAuthStatus` (reached from `RenewDueLogins` and `RenewLoginAhead`)
  - `PATTERN-child-processes` says a spawn inside a polling probe logs at Debug, not Info, and logging in a loop follows the logger's Level policy.
  - The diff puts the Info-logged `claude auth status` spawn on a fixed poll: once a minute per due account in the dobby, and every 30 s per waiting run. When the command does not replace the token, it logs two Info lines per spawn for up to 15 minutes.
  - Evidence: `loginrenew.go` `runAuthStatus` `logger.Info(...)` twice; `pattern/PATTERN-child-processes.md` "Spawn observability", Info for a lifecycle spawn and Debug for a spawn inside a polling probe.
- **F5 — LOW, consistency.** `docs/overview.md:307, 1006-1007`
  - The prime dobby's duties (the `dobbyengine` tree line and the tenter-policy watch paragraph) do not name the new login keep: renewing due logins while `shuttle.tenting` is on, and the `[login]` notice two days ahead.
  - Evidence: `overview.md:307`, `:1006-1007`; diff `dobbyengine/logins.go`.

I created no throwaway repositories.

Tool calls:
1. Searched for `login-resumed`/`resumedLogin`, `LoginRenewer` implementers, docs stating the README rule, and table tests. The manifest lacked references outside the diff.
2. Grepped `docs/overview.md` for the Settings description and `docs/reference/claude-accounts.md` for `lym claude account` and login mentions. The manifest held no user docs.
3. Read `overview.md:532-544` and `claude-accounts.md:336-400` to confirm the stale wording in place.
4. Grepped both docs for `login`/`renew` mentions to see whether login renewal was documented before. Not in the manifest.

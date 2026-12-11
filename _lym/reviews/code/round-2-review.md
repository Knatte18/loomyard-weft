---
verdict: APPROVED
findings:
  - id: F11
    carries: F2
    severity: LOW
    class: decision
    location: internal/shuttleengine/claudeengine/loginrenew.go#loginRenewalArgs
    summary: Both renewers still rest on `claude auth status` replacing an access token that is valid but expires within 15 minutes, which nothing in the repository shows. The record's rulings arbiter-r1-53dc8a and parent-18ad1e accept that gap and keep it under To check by hand, but no listed added entry settles the held finding, so it stays open for the parent.
    fix: "Change no code. The parent settles it with one of two choices. One is to accept the gap as the rulings arbiter-r1-53dc8a and parent-18ad1e in _lym/discussion/decision-record.md already do, with the follow-up note tented-token-ren-followup-53dc8a verifying the margin. The other is to verify on a real account that the command stores a new token within 15 minutes of expiresAt, then tune loginRenewAhead in internal/shuttleengine/loginrestart.go and internal/dobbyengine/logins.go to the margin it honours."
  - id: F12
    carries: F3
    severity: LOW
    class: scope
    location: internal/dobbyengine/logins.go#keepLogins
    summary: The keep renews an account only when its file token expires before now+15m. A tented waiter whose session fails its login on a file token that is not near expiry still gets no outside renewal. The gap is narrower than round 1 stated, since a failure on an expired file token is due and the keep picks it, and a token that another process stored is taken up by RenewLogin inside the tent. Only a refused, unexpired file token stays uncovered, and `claude auth status` may not replace a token it reads as valid (F11).
    fix: "Two choices, since the fixer verified that the request's location is missing: the per-user state directory holding claude-accounts is a guarded path no tented session writes (internal/shuttleengine/tenter.go, Runner.guardedPaths, which appends standalonestate.UserStateDir()). Choice one is to accept the gap: the keep covers every failed login on an expired file token, and leave the code as it stands. Choice two is to build the request path: name a never-tracked hub-level directory in internal/lymdirs and grant it to tented sessions in the tenter policy. Then have RenewLogin, when it refuses inside a tent in internal/shuttleengine/claudeengine/loginrenew.go, write a request naming the config directory and the refused digest. Have RenewDueLogins pick a requested account under renewLoginUnderLock and remove the request once it is served or the login ran out."
  - id: F13
    carries: F6
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:97
    summary: The door now reads one-way, which matches the README row the diff pushes to the Bolt remote. The blast radius `hub` still names less than the diff can break. The keep renews the registered Claude accounts, which every hub on the machine shares, and its lock and back-off records sit in the machine-wide claude-accounts directory (lymdirs.ClaudeLoginRenewalDirName under Claude.machineDir). A wrong renewal or a stuck lock so breaks the logins of every hub on the machine.
    fix: "In _lym/landing/summary.md under ## Merge danger, set the line to `**Blast radius:** machine`, that one word alone, and keep `**Door:** one-way`."
prior:
  - id: F1
    status: resolved
    answer: RenewLogin, RenewLoginAhead and RenewDueLogins each run the command only through renewLoginUnderLock. It takes lock.AcquireWriteLockWithin on a path under lymdirs.ClaudeLoginRenewalDirName in the machine-wide directory, and re-reads the credentials file under the lock with each caller's own test. A process inside a tent returns before the lock, so no tented process needs the guarded state directory.
  - id: F2
    status: open
    answer: Carried as F11. The rulings in the record accept the gap, but the format resolves a held finding only by an added entry's title, and none was added.
  - id: F3
    status: open
    answer: Carried as F12 at LOW, with the narrower gap stated.
  - id: F4
    status: resolved
    answer: RenewDueLogins runs one account per call and keeps a back-off record from a minute doubling to an hour, beside the lock. One keep stalls the tick for at most the lock wait plus the command, both bounded by loginRenewalTimeout, so 60 s in the worst case of a contended lock and 30 s otherwise.
  - id: F5
    status: resolved
  - id: F6
    status: open
    answer: Carried as F13. The door is fixed, and the blast radius still names less than the machine-wide accounts the keep renews.
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
    answer: restartAheadOfLoginExpiry clears watch.noticed and watch.failedAt before recordLoginWatch on a restart that began and did not finish the run.
  - id: F10
    status: resolved
    answer: keepLogins carries the prior Noticed entry over a zero LoginEndsAt, and TestKeepLogins steps A through an unknown end and back without a second post.
---

### [LOW] `claude auth status` renewing a still-valid token is unverified (carries F2)

**Location:** internal/shuttleengine/claudeengine/loginrenew.go#loginRenewalArgs

**Issue:** The renewal ahead of expiry, in the waiter and in the prime dobby's keep, assumes that the command replaces a token that expires within 15 minutes.
The code comments do not claim it, since `loginRenewalArgs` says whether it renews is Claude Code's own.
The summary keeps it under To check by hand.
The record's rulings accept the gap, but no added entry settles the held finding, so it stays open for the parent.

### [LOW] An unexpired refused token gets no outside renewal (carries F3)

**Location:** internal/dobbyengine/logins.go#keepLogins

**Issue:** `RenewDueLogins` picks only a file token whose `expiresAt` is before `due`.
A failed login on an expired file token is due, so the keep serves the case the entry describes in the common case.
`RenewLogin` inside the tent also takes up a token another process stored.
What remains uncovered is a file token the provider refuses while it is not near expiry.
No directory exists that a tented waiter writes and the dobby reads: the per-user state directory is guarded in `Runner.guardedPaths`.

### [LOW] Blast radius names the hub where the keep reaches the machine (carries F6)

**Location:** _lym/landing/summary.md:97

**Issue:** The prime dobby's keep runs `claude auth status` on registered accounts that every hub on the machine shares.
Its lock and back-off records live under the machine-wide claude-accounts directory.
A wrong renewal, such as one that spends a refresh token, or a lock held too long, breaks those accounts for every hub on the machine, not only this hub.

## Focus answers

- Serialization: all three renewers serialize per config directory through `renewLoginUnderLock`, re-read the credentials under the lock, and name the lock through `lymdirs.ClaudeLoginRenewalDirName` under the machine-wide directory, not in Claude's config directory.
  Several waiters on one account still each run the command every 30 s while the renewal fails, but in turn, never at once; parent ruling parent-18ad1e accepts that cost.
- Back-off and stall: a failing account backs off from a minute to an hour in a record that survives the dobby's fresh engine per keep.
  One keep can stall the tick for up to 60 s when another renewer holds the lock, because the lock wait (30 s) comes before the command (30 s); with no contention it is 30 s.
  That falls short of BLOCKING, so this incremental round raises no new finding for it.
- Tented failure off the window: no request path was added; see F12.
- Claims about `claude auth status`: the code and the summary make no claim beyond what the repository shows.
  The `loginRenewAhead` comment in `internal/dobbyengine/logins.go` says the waiter then finds the token the keep stored, which holds only if the command renews within the window.
  F11 covers that.
- Notice state: a restart ahead of expiry clears `noticed` and `failedAt`.
  A keep that reads an end as unknown carries the prior notice over, so it posts no second notice.
  A failed account read returns before the state is written.
- Docs: `docs/overview.md`, `hubSettingsTable`, `internal/boardengine/doc.go` and `docs/reference/claude-accounts.md` now say the table holds no farm address and no account usage, and that the re-login row alone names the machine's accounts.
  None still says the table holds no per-machine account data.
- Merge danger: the door is right; see F13 for the blast radius.

`go vet` over `internal/shuttleengine`, `internal/shuttleengine/claudeengine`, `internal/dobbyengine` and `internal/beamcli` is clean.

---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/loginrenew.go#runLoginRenewal
    summary: "Nothing serializes renewals of one config directory: the prime dobby (once a minute), every untented waiter (every 30 s, ahead and after a failed login) and several waiters on one account can each run `claude auth status` on the same credentials inside the same 15-minute window, so two refreshes can spend one rotating refresh token, which is the loss of the account login the change exists to prevent."
    fix: "In internal/shuttleengine/claudeengine/loginrenew.go, make every path that runs the renewal command (RenewLogin, RenewLoginAhead and RenewDueLogins) take a per-config-directory write lock through internal/lock (`lock.AcquireWriteLockWithin`, bounded by loginRenewalTimeout) around the command. Under the lock, re-read the credentials with readLoginToken first and skip the command when the file already holds a token that satisfies the caller's own test: usableAt and different from the refused one for RenewLogin, `replaces` for RenewLoginAhead, and expiry after due for RenewDueLogins. A second renewer then takes up the first one's token. Unverified: the lock file's path must be named through internal/lymdirs per PATTERN-lym-files, and I did not find the helper that names a per-config-directory lock there; add one if none exists rather than putting the lock in Claude's config directory. Add one tier0 row to TestClaude_RenewDueLogins where the stand-in for Claude Code finds the lock held and the file already renewed, and assert that no command runs."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/loginrenew.go#loginRenewalArgs
    summary: "Both new renewers rest on `claude auth status` replacing an access token that is still valid but expires within 15 minutes, and nothing in the repository shows that it does. If Claude Code refreshes only inside its own shorter margin, both renewers spawn the command every 30 s and every minute until that margin, and the session refreshes in memory at that same moment, so the rotation hazard stays. The change description itself lists this as unchecked."
    fix: "Defer to the run's parent, who settles it with the operator. Choice one is to verify on a real account, with a token within 15 minutes of expiresAt, that `claude auth status` stores a new token, and record the result in the change description's checks. Choice two applies if it does not: accept that the renewal ahead only works inside Claude Code's own margin, and have the fixer move loginRenewAhead in internal/shuttleengine/loginrestart.go and internal/dobbyengine/logins.go to a value the verification shows the command honours. The fixer cannot verify this from the branch, since every test uses a stand-in for Claude Code."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/dobbyengine/logins.go#keepLogins
    summary: "The entry asks a process outside every tent to run the renewal after an authentication failure for a run whose waiting process is tented, but the dobby renews an account only when its file token expires before now+15m (RenewDueLogins skips every other token). A tented waiter whose session fails its login on a token the provider refuses outside that window gets no outside renewal, and has only RenewLogin's inside-a-tent path, which renews nothing."
    fix: "When RenewLogin refuses inside a tent in internal/shuttleengine/claudeengine/loginrenew.go, have it write a renewal request naming the run's config directory and the digest of the refused token. Have RenewDueLogins also pick each requested account and run the command under F1's lock, counting it renewed when the file then holds a usable token other than the refused digest. Remove the request once it is served or once the account's login has run out. The waiter's next renewalDue retry (every tentingCheckEvery) then finds the stored token through RenewLogin's existing unexpired-and-different branch. Unverified: where the request lives. It must be a path a tented waiter can write and the prime dobby can read, named through internal/lymdirs, and I did not establish which existing directory meets both. Extend TestClaude_RenewDueLogins with a row for a requested account whose token is not due."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/loginrenew.go#RenewDueLogins
    summary: "The login keep runs synchronously in the prime dobby's tick, before the scheduling steps, and RenewDueLogins runs one Claude Code command of up to 30 s per due account, serially, every minute. An account whose command keeps failing, such as one whose stored refresh token was rotated away while refreshTokenExpiresAt has not passed, is retried every minute without end and stalls the tick each time."
    fix: "In RenewDueLogins, keep a per-account back-off on the Claude value: after a failed renewal of an account, skip that account until a delay passes that starts at loginKeepInterval's minute and doubles to an hour while it keeps failing, and reset it on a success. Also run at most one account's command per call, the account whose token expires first, so one keep costs at most loginRenewalTimeout. Add a tier0 row to TestClaude_RenewDueLogins where a failing account is not run again on the next call within its back-off."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:539
    summary: "docs/overview.md still lists the README hub settings table's rows as gate slots, farm, intake, default recipe and profiles. It still says the table holds no account data because the README may be pushed to a public remote, while the diff adds a Re-login row naming this machine's accounts and their login ends. The prime dobby's duties (line 307, and the paragraph at lines 1006-1007) do not name the new login keep or its [login] notice."
    fix: "In docs/overview.md at lines 539-541, add the re-login row to the listed rows, and reword the rule so that the table holds no farm address and no account usage, while its re-login row names, per account on the rendering machine, the time left until the account needs a new login. In the internal/dobbyengine/ tree line at line 307 and after the tenter-policy paragraph at lines 1006-1007, add the prime dobby's login keep in one sentence each: while `shuttle.tenting` is on, it renews each account whose access token expires within fifteen minutes, and it tells the orch once per account whose login runs out within two days, naming `lym claude login` for it."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:86
    summary: "The Merge danger section calls the door two-way, yet the diff puts this machine's account names and login ends into the README hub settings table, which the code's own comment says is pushed to the Bolt remote, which may be public. Once pushed, that cannot be taken back. The blast radius `shuttle` also names less than the diff can break: the prime dobby's tick (dobbyengine, beamcli) and the board README render (boardengine, hubgeom) change too."
    fix: "In _lym/landing/summary.md under ## Merge danger, set the line to `**Door:** one-way` and the blast radius line to `**Blast radius:** hub`, each holding that word alone."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/beammodes.go#hubSettingsTable
    summary: "The hubSettingsTable doc comment, and internal/boardengine/doc.go beside it, keep the sentence that the table holds no account usage because it would describe one machine and the README may be public, right beside the new sentence saying its last row names this machine's accounts. The comment now contradicts the row it documents."
    fix: "In the hubSettingsTable doc comment in internal/boardengine/beammodes.go and in internal/boardengine/doc.go, reword the sentence to state the rule that holds now: the table holds no farm address and no account usage, and its re-login row alone names the rendering machine's accounts, with when each needs a new login."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/reference/claude-accounts.md:338
    summary: "The description of `lym claude account show` lists each account's directory, admission, refusal end, windows and active sessions, but not the new login line. Its later line that the token is never renewed (line 369) now reads against lym renewing tokens through the dobby keep and the renewal ahead."
    fix: "In docs/reference/claude-accounts.md at lines 340-341, add that each account also shows when its login runs out: the time left and the moment, that it ran out with its `lym claude login` step, or that it is not known. At line 369, narrow the sentence to the usage reader: the usage reader renews no token, so it skips one near its expiry."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/loginrestart.go:180
    summary: "A successful restart ahead of expiry sets watch.restarted but leaves watch.noticed and watch.failedAt from an earlier failed-login episode, which only restartAfterLoginFailure resets. After a turn start clears authFailed mid-episode and the ahead path restarts the session, the next real failed login is noticed to nobody, because noticeLoginNotRenewed returns early while noticed stays true."
    fix: "In restartAheadOfLoginExpiry in internal/shuttleengine/loginrestart.go, inside the `err == nil && !finished` branch and before run.recordLoginWatch(), set `watch.noticed, watch.failedAt = false, time.Time{}`, as restartAfterLoginFailure does after its renewal."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/logins.go#keepLogins
    summary: "keepLogins rebuilds State.Logins.Noticed each keep from only the accounts whose login end reads non-zero and within two days. A keep that reads an already-noticed account's end as unknown, for example while its credentials file is being rewritten, drops it, and the next keep posts it a second time. That contradicts the doc's claim that no account is posted twice."
    fix: "In keepLogins, carry over an account's prior Noticed entry when its LoginEndsAt reads as zero, copying `current.Logins.Noticed[account.Name]` into noticed when it is present, so only a changed known end or one outside the two-day span drops it. Add a step to TestKeepLogins where account A reads as unknown for one keep and then again with its original end, and assert that A is not posted again."
---

### [MEDIUM] Concurrent renewals of one config directory are unserialized

**Location:** `internal/shuttleengine/claudeengine/loginrenew.go#runLoginRenewal`

**Issue:** `runAuthStatus` takes no lock.
The dobby's keep (`logins.go`, once a minute), each untented waiter's `restartAheadOfLoginExpiry` (every `tentingCheckEvery`, 30 s) and `restartAfterLoginFailure` can all fire on the same token in the same window, since they share the 15-minute trigger.
With a rotating refresh token, the second refresh spends a refresh token the first one already rotated away.
Focus point 4 asked whether anything serializes them: nothing in the diff does.

### [MEDIUM] The renewal ahead rests on an unshown Claude Code behaviour

**Location:** `internal/shuttleengine/claudeengine/loginrenew.go#loginRenewalArgs`

**Issue:** The comment at `loginrenew.go:33-37` says only that whether the command renews a token it finds expired is Claude Code's own.
`docs/research/platform/account-dir-trial-2026-12.md:101` records issue times, not a refresh margin.
`_lym/landing/summary.md` lists the 15-minute behaviour under "To check by hand".
Focus point 1 is settled this way: nothing in the repository or the record shows it.
If the command does not renew early, both renewers fail at every check until Claude Code's own margin, which is also when the tented session renews in memory.

### [MEDIUM] The dobby does not renew after a failed login outside the expiry window

**Location:** `internal/dobbyengine/logins.go#keepLogins`

**Issue:** `RenewDueLogins` skips a token whose `expiresAt` is after `due`, which is `now+15m`.
The entry asks the outside process to renew for a tented waiter after an authentication failure too.
That is built only where the failure falls inside the expiry window, where the keep's renewal and `RenewLogin`'s branch for an unexpired, different token meet.
Focus point 2: a refused token not near expiry gets no outside renewal, and the tented run sends its one `[tenter]` notice and retries every `tentingCheckEvery` without success.

### [MEDIUM] The login keep blocks the dobby tick and retries a failing account without end

**Location:** `internal/shuttleengine/claudeengine/loginrenew.go#RenewDueLogins`

**Issue:** `stepFailed(&d.loginKeepFailures, …, d.keepLogins(ctx, now))` runs before the scheduling steps in `loop.go`'s `tick`.
Each due account costs up to `loginRenewalTimeout`, serially, every `loginKeepInterval`.
Focus point 6: `stepFailed` logs the failure once per episode, but nothing backs off a persistently failing account.

### [MEDIUM] docs/overview.md misses the re-login row and the login keep

**Location:** `docs/overview.md:539`

**Issue:** Lines 539-541 list the hub settings rows and state that the table holds no account usage because the README may be public.
Line 307 and lines 1006-1007 list the prime dobby's duties without the login keep.

### [MEDIUM] Merge danger calls a two-way door for a change that pushes account data outward

**Location:** `_lym/landing/summary.md:86`

**Issue:** The rubric makes a two-way call a finding when the diff pushes anything outward.
The new Re-login row lands in the README that `hubSettingsTable`'s own comment says is pushed to the Bolt remote, which may be public.
The blast radius `shuttle` leaves out the prime dobby's tick and the board render, which the diff also changes.

### [LOW] The hub settings table's comment contradicts its new row

**Location:** `internal/boardengine/beammodes.go#hubSettingsTable`

**Issue:** The comment keeps the rationale that the table describes no single machine, directly under the sentence adding a row of this machine's accounts; `internal/boardengine/doc.go:102-103` does the same.

### [LOW] claude-accounts.md does not describe the login line

**Location:** `docs/reference/claude-accounts.md:338`

**Issue:** The `lym claude account show` description omits the `login:` line, and line 369's statement that the token is never renewed is now too broad.

### [LOW] A restart ahead of expiry leaves a stale notice episode

**Location:** `internal/shuttleengine/loginrestart.go:180`

**Issue:** Focus point 5: `restarted` and `recordLoginWatch` are set as after a failed-login restart, but `noticed` and `failedAt` are not cleared.
A later real failure is then silenced.
On the rest of point 5, the account `relaunchUnderAccount` resumes under is the one the run's record names, which is the one renewed.
A restart repeats only when the new launch records a token still inside the window, and a token from the dobby or from Claude Code carries hours of validity.

### [LOW] A transient unknown login end re-posts a notice

**Location:** `internal/dobbyengine/logins.go#keepLogins`

**Issue:** `noticed` holds only accounts that read with a known end inside the span, so one keep that reads an end as unknown drops the account's entry.

## Rejected

- PATTERN-child-processes log level for `runAuthStatus` (lens code-affected-set F4): a renewal is a lifecycle spawn, made once per due token and not a polling probe. Its repetition happens only under the failure F2 and F4 cover, and F4's back-off removes it.
- Held token read at Prepare before the session starts (lens code-correctness F4): the window between Prepare's read and the session's own read is seconds, a tented session cannot store its own startup refresh, and the worst outcome is one restart of an idle session.
- Rename of `login-resumed.json` across an upgrade (lens code-correctness F6): it needs a Wait that re-attaches across a binary change with a restart pending, gives at most one misworded notice, and code-quality forbids compatibility shims for internal records.
- The two `Loosened-Check:` trailers on f8e83507e: they name rows that 05df6fb17 added inside the range and that are absent at the review base, so nothing was loosened.
- Focus point 3, tented sessions with no waiting process: `restartAheadOfLoginExpiry` reaches only runs with a live Wait. I could not establish that any tented session runs without one, since `tenter.go` tents the sessions a runner launches, so nothing is raised.
- Focus point 7, README churn and cost: the README already carries ages measured at render (`FormatAge` in `render.go`), so the time left adds no new kind of churn, and a new login shows at the next render. No figure shows that the overview read per render is costly. The question of whether account data belongs in the public README is covered by F6 and F7, and the entry asks for the row.
- Focus point 8, untested paths (the hubLogins wiring, the README row, the letter filter in RenewDueLogins): none broke before or guards a critical break the rubric names, and the README row is output only a human reads.

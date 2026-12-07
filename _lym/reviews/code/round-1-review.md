---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/pusher.go:98
    summary: No test pins that the pusher verb wires newPusherPrePushCheck; reverting it to newPrePushCheck passes every test yet pushes a paused run's diverged or origin-ended branch unchecked
    fix: "Pin the verb's wiring with a test that fails if pusher.go passes newPrePushCheck. One way: have pusherDeps build the pair's check itself (call newPusherPrePushCheck(t.Location, shedrun.SelfRunID) inside pusherDeps for a pair target instead of taking it as a parameter), then add a pair case to TestPusherDeps in internal/loomcli/pusher_test.go that pauses the pair through pauserecord.Update, as TestNewPrePushCheckSkip does, and asserts the deps' Guard does not skip the check on the paused pair. Unverified: whether pusherDeps' other callers need to inject their own check, and whether the Guard closure can be observed to run the check without a reconcile seam; if not, extract the verb's check choice into one named function the verb calls and assert on it in TestNewPrePushCheckSkip."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/runpusher/run_test.go:304
    summary: No test fails if settleLevelEntry stops clearing Declined, CheckStop and LastFailure, and a stale CheckStop on a held entry would keep holding a paused run's pusher because pairHeld reads CheckStop without checking Owed
    fix: "In TestRun's row ALevelPassKeepsAHeldEntryAsNotOwed (internal/runpusher/run_test.go), seed the entry with Declined: \"its pre-push check stopped it: diverged\", CheckStop: true and LastFailure: \"push owed\" beside its HeldRecords and timing, and extend the row's check to require entry.Declined == \"\", !entry.CheckStop and entry.LastFailure == \"\". Unverified: that the row fails once the three clears in settleLevelEntry are removed; run it against that change once."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:45
    summary: "The Merge danger door is two-way, yet the diff pushes outward what it did not before (a paused run's commits now reach origin) and changes the push ledger entry format other binaries read (declined, check_stop, last_failure)"
    fix: "In _lym/landing/summary.md's ## Merge danger section, change the line to `**Door:** one-way`, leaving the word alone on the line."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:46
    summary: "The blast radius `pusher` names less than the diff can break: the new amend row is installed in every session's Bash PreToolUse hooks, and the dobby's push summary text changes"
    fix: "In _lym/landing/summary.md's ## Merge danger section, change the line to `**Blast radius:** hub`, one word alone."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/run.go#recordDeclined
    summary: recordDeclined tests CheckStop precedence and Owed on a read taken outside the ledger lock, then overwrites inside Update without testing again, so a racing start can drop a pusher's CheckStop or write a reason onto an entry just settled as not owed
    fix: "In recordDeclined, keep the early Read only as a fast path, and inside the pushledger.Update closure test again: `if !found || !entry.Owed() || (entry.CheckStop && !why.checkStop) || (entry.Declined == why.reason && entry.CheckStop == why.checkStop) { return entry, found, nil }` before setting Declined, CheckStop and changed. Returning keep equal to found leaves an absent entry absent, since Update removes the entry when keep is false."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/run.go#markOwed
    summary: markOwed clears CheckStop before attemptPush reads the pause and runs the guard, so a pusher that a hub pause then stops replaces the check stop with the plain hub-pause reason, contrary to the change description's claim that the check stop is kept over a plainer reason
    fix: "In markOwed, leave CheckStop and its Declined as they are when entry.CheckStop is set (clear Declined only when CheckStop is false, and return early on an owed entry whose only reason is a check stop), and clear Declined and CheckStop in recordAttempt instead, which runs only once the pause read and the guard let the attempt through. Keep TestRun's row APusherServingTheTargetClearsAnEarlierCheckStop passing, and add a row where a holding pause stops a pusher seeded with a check stop and the entry keeps CheckStop true and its check-stop reason."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/run.go#noteDeclined
    summary: noteDeclined writes a transient failure as Declined with the stoppedPrefix reason, and owedLine reads every Declined as not retried, so the summary tells the orch a step is needed for a branch the dobby's next tick restarts by itself
    fix: "In noteDeclined, when why.reason is empty, write the failure into the entry's LastFailure instead of Declined (Declined stays for the reasons a pusher or its start names), so owedLine reports it as retried after its last push failed. A refused push still reads first through PushSummaryDeps.Refused in owedLine. Update TestRun's rows that expect \"its pusher stopped on: push refused\" in Declined to expect it in LastFailure. Unverified: that every failure ending the pusher without a reason is retried by the next start; a hand-over failure is recorded by the start's hand-over reason on the next tick."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/prepush.go#guard
    summary: When a pause already covers the run, the pause seam pauses nothing, yet guard still posts that the run was paused before its push
    fix: "Have the pause seam report whether it paused (pause func() (paused bool, err error)), and in guard post `<slug>: stopped before its push, already paused: <reason>` when it did not pause, keeping `paused before its push` for a pause it made. Update the prePushCheck stubs in loomcli's tests to the new seam signature."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-scope
    location: internal/runpusher/run.go#Run
    summary: Two exits of Run leave a push unpushed without saying why, against the Goal's pusher that declines says why in its output and its log
    fix: "Make workRemains return the reason whyNotPush gives, and in Run, when it is not empty, call noteDeclined(ctx, deps, decline{reason: reason}, nil) and return it. On the re-take of the lock that fails, log the same Info line as the first take and return reasonLockHeld."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/tendercli/cli.go:281
    summary: The resume help and internal/tenderengine/doc.go:41-42 still say a lift spawns the pair pusher a pause held back, while a run pause now holds it back only after a check stop
    fix: "In internal/tendercli/cli.go's resume Long text and internal/tenderengine/doc.go:41-42, say a lift starts the background pusher of each pair the lifted entries covered that holds commits origin lacks, which a hub pause or a stop of its pre-push check held back, keeping the rest of each sentence."
  - id: F11
    severity: LOW
    class: design
    origin: handler
    location: internal/shellguard/amend.go#amendCommandPattern
    summary: "The amend deny lets `git -c key=value commit --amend` through: the -c flag's value word does not open with a dash, so the flag-word loop stops before commit"
    fix: "In amendCommandPattern, add a -c alternative that takes its value word beside the -C one, as `(-C[[:space:]=]+` + word + `|-c[[:space:]]+` + word + `|-` + word + `)`, and say in its doc comment that -c takes its value word. Add a deny row `{\"amend\", \"commit_amend_after_dash_c_config\", \"git -c user.name=x commit --amend\", true}` to TestRows_PatternsDenyAndAllow in internal/shellguard/rows_integration_test.go, then regenerate the claudeengine settings golden."
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/prepush.go:38
    summary: The prePushCheck.skip field comment and the skipsCheck doc still say a pause covering the run skips the check, which now holds only for the commit's check and not the pusher's
    fix: "In the prePushCheck.skip field comment, say a pause covering the run skips the check unless the check is the pusher's; in the skipsCheck doc, say pauseCovers reports whether a pause the check yields to covers the run."
  - id: F13
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/run.go#pushUntilLevel
    summary: The check-stop reason embeds the wrapper text of errPushStopped, so the ledger and the summary read its pre-push check stopped it, loomcli, the push was stopped before it ran, then the reason
    fix: "In loomcli's guard, return the stop as an error whose message is the reason alone while still wrapping errPushStopped for errors.Is (for example a small type whose Error returns the reason and whose Unwrap returns errPushStopped), so checkStopPrefix + stop.cause.Error() reads the reason once."
---

### [MEDIUM] The pusher verb's wiring of the check that runs under a pause is untested

**Location:** `internal/loomcli/pusher.go:98`
**Issue:** `TestNewPrePushCheckSkip` pins only the builder `newPusherPrePushCheck`; `TestPusherDeps` injects `stoppingPrePushCheck()`.
Nothing fails if the verb goes back to `newPrePushCheck`, which skips the check on a paused run, so a paused run's diverged or origin-ended branch would be pushed unchecked: the incident the added entry asks this change to cover.

### [MEDIUM] The level settle's clearing of the new reason fields is untested

**Location:** `internal/runpusher/run_test.go:304`
**Issue:** `settleLevelEntry` clears `Declined`, `CheckStop` and `LastFailure`, but the row that drives it seeds none of them.
`starter.pairHeld` reads `entry.CheckStop` without checking `Owed()`, so a stale check stop left on a held entry keeps a paused run's pusher from starting, the defect class this task fixes.

### [MEDIUM] The Merge danger door is called two-way

**Location:** `_lym/landing/summary.md:45`
**Issue:** The diff pushes to origin what it did not before, a paused run's commits, and adds three keys to the push ledger entry that other binaries read and rewrite.
The rubric makes a `two-way` call a finding for either change.

### [LOW] The blast radius names only the pusher

**Location:** `_lym/landing/summary.md:46`
**Issue:** The `amend` row is installed in every session's Bash hooks, the orch's included, and the dobby's push summary changes its text and closing sentence; `pusher` covers neither.

### [LOW] recordDeclined decides outside the ledger lock

**Location:** `internal/runpusher/run.go#recordDeclined`
**Issue:** The CheckStop precedence and the owed test run on an unlocked read; the `Update` closure then writes unconditionally.
A start racing a pusher's check stop can clear that stop, and the next start under the run pause spawns a pusher that runs the check and mails again.

### [LOW] markOwed clears a check stop before the pause read

**Location:** `internal/runpusher/run.go#markOwed`
**Issue:** A pusher started by hand under a hub pause, with the run paused after a check stop, clears `CheckStop` in `markOwed`, then stops on the hub pause and records the plain hub-pause reason.
The summary then hides the divergence, which the change description says the ledger keeps over a plainer reason, and once the hub pause lifts the run pause no longer holds the start.

### [LOW] A transient pusher failure reads as needing a step

**Location:** `internal/runpusher/run.go#noteDeclined`
**Issue:** A pusher that ends on a failed read writes `its pusher stopped on: …` into `Declined`; `owedLine` reads every `Declined` as not retried, so the closing sentence says the branch needs the step its reason names, while the dobby's next tick restarts that pusher and the reason names no step.

### [LOW] The check's notice says it paused a run it did not pause

**Location:** `internal/loomcli/prepush.go#guard`
**Issue:** Under a pause of the run, the pusher's check now runs and its `pause` seam skips `PausePair`, but `guard` still posts `paused before its push`.
The orch reads a pause this check never made, and its resume is someone else's.

### [LOW] Run still exits silently on two paths

**Location:** `internal/runpusher/run.go#Run`
**Issue:** After a level pass, `workRemains` can find a refused push, a hand-over mark or a gone worktree for a commit made meanwhile; `Run` returns no reason and logs nothing.
A failed re-take of the lock returns silently too, unlike the first take.
The Goal asks a pusher that declines to say why in its output and its log.

### [LOW] The resume docs give the old reason for spawning pushers

**Location:** `internal/tendercli/cli.go:281`
**Issue:** The resume help and `internal/tenderengine/doc.go:41-42` say a lift spawns the pusher a pause held back; a run pause alone no longer holds it back.

### [LOW] The amend deny misses git -c before commit

**Location:** `internal/shellguard/amend.go#amendCommandPattern`
**Issue:** The flag loop takes `-C` with its directory word and any other word opening with a dash.
In `git -c user.name=x commit --amend`, the value word does not open with a dash, so the pattern never reaches `commit` and the amend passes.
`git -c` is an ordinary spelling, and the pattern's doc comment names no such gap.

### [NIT] The skip docs describe only the commit's check

**Location:** `internal/loomcli/prepush.go:38`
**Issue:** The `skip` field comment and the `skipsCheck` doc still say a pause covering the run skips the check; the pusher's check no longer skips on one.

### [NIT] The check-stop reason repeats the wrapper text

**Location:** `internal/runpusher/run.go#pushUntilLevel`
**Issue:** `checkStopPrefix + stop.cause.Error()` yields `its pre-push check stopped it: loomcli: the push was stopped before it ran: origin moved …` in the ledger and the orch's summary.

## Focus verdicts

- Pauses and holds in `runpusher`: a hub pause and a Bolt hold of the run still hold the start (`pairHeld`) and each attempt (`PauseHolds` reads `readPause`); a hand-over mark still stops both; a diverged or origin-ended branch still stops the push, since the pusher's check now runs under a run pause.
  The pusher process's network gate takes its slug from the Bolt directory it starts in, so a run pause does not gate its git calls.
  A check stop holds the start only while a pause of the run stands, and a resume releases it; no restart loop follows, though F5 and F6 can drop the stop early and cost one more notice.
- The ledger reason: cleared by a serving pusher and by a level settle, and `LastFailure` by a landed push; concurrent writes are F5.
  An older binary decodes the entry tolerantly and drops the new keys on a rewrite, losing only the reason.
- The sync alarm: the trigger (`PushTiming.NoticeAfter`) and the delivery (`d.deps.Notice`, wired in `beamcli/dobbydeps.go` as a dobby notice line) are unchanged; the diff adds since when and why for each owed target, a diverged-branch check stop included.
- Pusher verb declines: F9 covers the two paths still silent; `--push-now` at a held lock prints and logs its reason.
- Amend deny: ordinary spellings are caught except `git -c` (F11); the heredoc move changes no pattern text and the existing heredoc rows still pass.
- Tests: no assertion was loosened; the `start_test.go` condition `tt.seeded == nil` narrows a check only for rows this diff adds, and the ratchet and deny counts tighten.
- The change description and `pattern/PATTERN-owner-machine.md`: borne out except the Merge danger lines (F3, F4) and the kept-over-a-plainer-reason claim (F6).

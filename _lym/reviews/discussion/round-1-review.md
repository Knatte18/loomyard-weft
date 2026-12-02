---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:140
    summary: "D9 and D11 make a hand-set worktree row a pin over the chain, but a stored row cannot tell a hand pin from a row lym's own launch, creation pick or usage-limit switch wrote, and the record never says how an older build's row reads"
    fix: "In D9, state the row's new shape: a pin marker that only `lym claude account set` run in a task worktree writes, with the launch, the creation pick and the usage-limit switch writing only the pick record (letter and number). State that a row without the marker, every row an older build wrote included, is no pin and is read only for display, and that the usage-limit switch decides `auto` from the resolved setting, not from the row's value. In D11, cite that marker as the first step of the lookup. Add to D9's tier0 criterion: a row an older build wrote with a number value does not override a changed entry `account` or a beam's task_account."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:109
    summary: "D7's activity signal rests on an unpinned Claude Code fact, that an idle session's status line does not run, and the design needs the unstated converse too: a session whose forks or subagents burn quota while its main conversation is quiet may run no status line and is counted as burning nothing, its burn spread over other launches"
    fix: "Research and record in D7, with its source and the Claude Code version: when Claude Code runs the status line command (its statusline documentation), and whether it runs while a session waits on a foreground tool call or on background subagents or forks. State the observed result and its pin (the doc page and version, or a recorded run and its output). If a session can burn quota without its status line running, change D7 so a launch counts as active from a signal that does run then, such as the recording hooks lym already writes (the events file the claudeengine doc describes), and say so in D8's share rule. Drop the Auto-mode assumption 'An idle session burns nothing (D7)' once the fact is pinned in D7. Unverified: the status line's behaviour during subagent work, which this review could not read in the repository."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:125
    summary: "D8's admission is unbounded when rate evidence is thin: a measured rate of 0, such as two minutes in which the percentage did not tick, makes every forecast equal the used percentage and admits every waiting task in one pass, and the no-rate rule does not say whether it also requires the forecast under the target, so an account at 95% with no rate admits two sessions"
    fix: "In D8, replace the rule 'An account with no rate at all admits a session while its active launches and open reservations number fewer than 2' with: the forecast check always applies; a key's rate counts only once it rests on a named minimum of active time within the rate span (a named constant in claudeengine), and an account whose every key lacks that evidence also admits only while its active launches and open reservations number fewer than 2. Add to D8's tier0 criterion: an account whose samples show a rise of 0 over less than the minimum active time admits two sessions and refuses a third; an account at 95% with no rate refuses."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:151
    summary: "D10's reservation carries only its id and account, but D8 adds each open reservation's rate to the burn, keyed by kind and model, and D10 has the first launch pass the reservation id on a status line whose D7 form carries only the launch's own id, so neither the burn nor the removal is defined"
    fix: "In D10, state that the reservation records the kind and model of the run's first row besides its id and account, and that D8 rates it by those keys. In D10 or D7, state that a run's first launch takes the reservation's id as its `--launch` id, so its first status line call finds and removes the reservation; keep D7's command form as it is."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:151
    summary: "D10 writes the reservation under the ledger's lock but does not put the forecast read and admit check in the same hold, so two hubs' dobbies on one machine can both admit onto one account at 82% and together reach 114%"
    fix: "In D10, replace 'The reservation, with its own id and account, is written under the session ledger's lock' with: the admission reads the ledger, samples and reservations, decides, and writes the reservation in one hold of the session ledger's lock, so two hubs' dobbies on one machine see each other's. Add to D10's tier1 criterion: two admissions on one account that interleave admit no more than the forecast allows."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:152
    summary: "A reservation lapses after 10 minutes while the run's first launch counts as active only from its first status line call, so a first launch delayed past the lapse leaves the account carrying neither, and D9 does not say whether the launch still takes a lapsed reservation's account"
    fix: "In D10, state what bounds the gap: either the reservation lives until the run's first status line call or the run ends, with the 10-minute lapse applying only to a reservation whose run never started a launch, or a run's first launch renews the reservation when it starts. In D9, state that the first launch takes the reservation's account only while the reservation is open, and picks afresh otherwise."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:119
    summary: "D8's rate is the mean of per-interval shares, but D7 spaces samples unevenly (at once on a change, else after a minute), so the unweighted mean overstates a steady burn, about 15 points an hour for a true 8"
    fix: "In D8, replace 'A rate for a window is the mean share over the samples of the rate span in which the key was active' with: a rate is the key's summed share of the rise over the rate span divided by the time the key was active in that span."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:96
    summary: "At the upgrade D6 leaves every per-hub window reading unread and reads only the told hub's per-hub block, so every account starts unread for every hub, D9's first key (seven_day reset) has no input, and a block another hub recorded is not seen"
    fix: "In D6, state that the first read of an account with no machine-store reading takes, once, the newest per-hub reading by its read time from every hub the machine's hub record names, and that the per-hub block read covers every such hub, not only the told one. In D9, state where an account with no seven_day reading falls in the order. Add both to D6's tier0 criterion."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:138
    summary: "D1 says every launch runs on a registered numbered account, but D9 keeps a resume on the account its run directory records, so a task run started before the upgrade, recorded on `default`, resumes on `~/.claude`, and neither decision states that exception"
    fix: "In D9, state what a resume of a run recorded on `default`, or on a number the registry no longer holds, does: either it resumes on its recorded directory as the one exception to D1, which D1 then names, or it relaunches with a resume on a freshly resolved account carrying the transcript, as D12 does for the orch. Add the case to D9's tier0 criterion."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:110
    summary: "Sessions launched before the change keep a status line without --kind and --launch for their whole life (a resume line is never rebuilt, and an orch passing D12's check is left alone), so they never count as active while D8 spreads their real burn over the launches it sees, and a sample from such a call may hold zero active launches"
    fix: "In D7, state that a call without `--launch` merges the reading and appends no sample, and that D8 attributes a rise only between samples that both hold an active launch. In D7 or the Open risks, state the bound: such sessions are uncounted until they end or relaunch, and name what ends them (the run's next fresh launch rebuilding the line), or have D12's beam-up also relaunch an orch whose launch record predates the status line flags."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:190
    summary: "D13's bound says it changes only the orch's own account, but a beam that sets no account inherits the place above's account (D11), so changing the prime's account moves every inheriting beam's orch, and writing the tasks' previous account into task_account freezes an inherited value against later changes above"
    fix: "Rewrite D13's bound to state both effects: the change also reaches the orch of each beam below that sets no account, relaunched at its next beam-up by D12; and the written task_account no longer follows a change at a place above. Or narrow the mechanism: write task_account only when the place itself set the account, and write the previous account into each inheriting child beam's account before the change. Add the chosen behaviour to D13's tier1 criterion."
  - id: F12
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:188
    summary: "D13 relaunches the orch from the verb, but the orch normally runs the verb through its own Bash tool, so the relaunch ends the session the verb runs inside, and the record does not say which process carries the relaunch"
    fix: "In D13, name the process that performs the relaunch and outlives the calling session, such as handing it to the orch's dobby or to a beam-up started detached through the existing beam-up path, and state that the verb returns once the relaunch is handed off. Add to D13's tier1 criterion that the verb run from inside the orch's pane completes the relaunch."
  - id: F13
    severity: MEDIUM
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:32
    summary: "D1 renames entries' account field through the value-rename step PATTERN-config-layers names, but that step renames values only in run_settings and walked worktrees' beam.yaml, and an entry's account field is not run_settings"
    fix: "In D1, state that the walk's value-rename step is extended to each board entry's `account` field, committed with the run_settings rename, and keep the beam.yaml rename as the step does it today. Name the same extension in the Constraint at line 215."
  - id: F14
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:246
    summary: "The D8 tier0 criterion's seven_day case gives no expected result, and its own figures (50%, 8 points an hour, horizon capped at 5 hours) forecast 90%, past the 85% target, for the first run"
    fix: "Replace the seven_day clause with a worked case: a seven_day window at 50% resetting in 120 hours with 2 points an hour per run admits a first run (forecast 60%) and a second (70%), where projecting to its reset would forecast 290% and refuse."
  - id: F15
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:234
    summary: "Open risks names a conflict with draft task config-version-skew (T7): D1's walk writes letters to board entries and beam.yaml on every walk, which an older build on another machine refuses until it updates; ordering the two tasks or accepting the gap is the parent's call"
    fix: "For the run's parent: choose to order this task after T7 `config-version-skew`, or to accept that another machine's older build refuses a lettered account until it updates. Record the choice as an added decision; the Open risks line then goes."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:139
    summary: "D9 calls the usage-limit relaunch the one resume that moves, but D12 and D13 also resume the orch on a newly resolved account"
    fix: "In D9, replace 'The one resume that moves is the usage-limit relaunch' with: a resume moves only in the usage-limit relaunch and in the orch relaunches of D12 and D13."
  - id: F17
    severity: LOW
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:31
    summary: "D1 reads a legacy number n as the n-th letter, which has no answer for n above 26, and a machine map that sends that letter elsewhere changes the number the legacy value meant"
    fix: "In D1, state what a legacy number above 26 reads as and what the walk writes for it, such as refusing it with a way forward naming the letter list, and state that a legacy number resolves through the machine's map once read as a letter."
  - id: F18
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:49
    summary: "D2's one-time seed takes every ~/.claude-account<n> directory present without register's refusal of a directory resolving to ~/.claude, so the seed lets through what register refuses"
    fix: "In D2, state that the seed skips a directory that resolves to `~/.claude`, as register refuses it, and add the case to D2's tier0 criterion."
  - id: F19
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:42
    summary: "D2 places the registry beside the hub registry, but internal/lymdirs names the hubs directory as holding the hub record and the area registry and nothing else"
    fix: "In D2, name the registry's place as its own directory under the per-user lym state directory, a sibling of the hubs directory, named by `internal/lymdirs`."
  - id: F20
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:126
    summary: "claude.pacing.rate_span is a free Machine key while D7 prunes samples at 24 hours, so a span over 24 hours averages over samples already gone"
    fix: "In D8, state that a rate_span over the pruning age is refused at config load with a way forward naming the key and the limit."
  - id: F21
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:219
    summary: "The PATTERN-shuttle-provider-seam constraint names only dobby, batten and board as reaching account state through the account capability, while D5's machine-start reconcile reads the Claude registry and D12's beam-up reads the account an orch launched under"
    fix: "Extend the Constraint at line 219: the registry, the launched-account record and the usage store reach `lym machine start`, `orchcli` and the overview only through `shuttleengine`'s account capability."
  - id: F22
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:103
    summary: "D7 does not say whether the status line's <account> is the number or the letter, nor what a call from a session outside any hub does, such as a D4 login started from D5's launcher, which today's RecordStatusLine refuses"
    fix: "In D7, state that `<account>` is the account number, and that a call with no hub merges the reading into the machine-wide store and stamps its launch with no hub."
  - id: F23
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:29
    summary: "D1 keeps the unset for a directory resolving to ~/.claude without stating the Claude Code behaviour it rests on (setting CLAUDE_CONFIG_DIR to the default directory moves .claude.json) or its pin"
    fix: "In D1, after 'keeping today's unset for a directory that resolves to `~/.claude`', add the reason and its pin: Claude Code reads `~/.claude` when the variable is unset and moves `.claude.json` when it is set to that directory, as recorded in `internal/shuttleengine/claudeengine/accountenv.go` on `accountEnv.unset`."
  - id: F24
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/support-log.md:86
    summary: "Question ledger entries no longer match their Decisions: Q4 still renames run_settings, which the lens review dropped from D1; Q6 names the account's mean as the one fallback against D8's kind-and-model, kind, account chain; Q12 relaunches on any difference against D12's usability check for auto"
    fix: "Update Q4 to drop `run_settings`, Q6 to name D8's three-level key chain and the rate span, and Q12 to name D12's check: equality under a letter, usability under `auto`; mark each 'revised at lens review'."
  - id: F25
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:255
    summary: "The Review criteria omit doc statements Decisions change: the PATTERN-config-layers background's per-task section gaining task_account and letters (D11, PATTERN changes), the PATTERN-lym-files background's machine-wide state, and the claudeengine doc's account passage, which names default, the threshold pick and an engine told no worktree launching on default (D1, D7, D9)"
    fix: "Add Review bullets: `pattern/PATTERN-config-layers.md`'s per-task section lists beam.task_account and describes D11's two settings and D1's letters; `pattern/PATTERN-lym-files.md` describes machine-wide state under the per-user state directory; `internal/shuttleengine/claudeengine/doc.go`'s account passage describes letters, the registry, the forecast pick and the status line's flags and no longer names `default` or the thresholds."
  - id: F26
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/discussion/support-log.md:73
    summary: "The 'Note on D8' line in Rejected alternatives is no rejected alternative"
    fix: "Move the 'Note on D8' line from `## Rejected alternatives` to the Turn 1 facts in `## Interview`."
---

# Round 1 review — claude-accounts-design

### [BLOCKING] A stored row cannot tell a hand pin from a pick

**Location:** `_lym/discussion/decision-record.md:140`
**Issue:** `accountRow` holds only `Value` and `Account` (`internal/shuttleengine/claudeengine/accountrow.go:18-24`), and a launch (`rowAtLaunch`), the creation pick and the usage-limit switch all write it. D9 and D11 make a hand-set row win over the chain, so every row an older build wrote from a numbered setting reads as a pin. A changed entry `account`, a beam's task_account and D13's protection of tasks then never reach those tasks. Raised by the existing-paths, bound-breaker, interactions and walkthrough lenses.

### [BLOCKING] D7's activity signal rests on an unpinned tool fact

**Location:** `_lym/discussion/decision-record.md:109`
**Issue:** "An idle session's status line does not run" is stated without an observed result or a pin, and repeated as an Auto-mode assumption. D8's equal share and D10's admission rest on the converse too: a session that burns quota through forks while its main conversation is quiet must still count as active. If the status line does not run then, the forecast undercounts exactly the heaviest rows (review fans) and pushes their burn onto other launches. Merged with the bound-breaker lens's F4.

### [BLOCKING] D8 admits without bound when rate evidence is thin

**Location:** `_lym/discussion/decision-record.md:125`
**Issue:** A measured rate of 0 is a rate, so the cold cap of 2 does not apply and the forecast equals the used percentage: every waiting task is admitted in one pass, the board entry's own scenario. The rule for an account with no rate does not say whether the target still applies, so an account at 95% with an empty sample log admits two sessions. Merged from the walkthrough lens's finding 1, the bound-breaker lens's F11 and the interactions lens's finding 7.

### [MEDIUM] The reservation lacks the fields D7 and D8 need

**Location:** `_lym/discussion/decision-record.md:151`
**Issue:** D8 rates an open reservation by kind and model, and D10 stores neither. D10 passes the reservation id on the status line, while D7's form has only the launch's own id. Merged from the interactions and walkthrough lenses.

### [MEDIUM] Admission and reservation are not one locked step

**Location:** `_lym/discussion/decision-record.md:151`
**Issue:** Two dobbies that read the ledger before either writes both admit onto one account and overshoot the target.

### [MEDIUM] A reservation can lapse before its launch is seen

**Location:** `_lym/discussion/decision-record.md:152`
**Issue:** If a first launch starts after the 10-minute lapse, the account counts neither a reservation nor an active launch, and D9 leaves the launch's account undefined.

### [MEDIUM] The unweighted mean overstates the rate

**Location:** `_lym/discussion/decision-record.md:119`
**Issue:** D7's uneven sample spacing gives short intervals that end on a tick a large share, which an unweighted mean of per-interval shares overweights.

### [MEDIUM] The upgrade starts every account unread

**Location:** `_lym/discussion/decision-record.md:96`
**Issue:** D6 drops the per-hub readings and reads only the told hub's block. That repeats the scribe-hub failure the rationale cites, and leaves D9 with no seven_day reset to order by. Merged from the walkthrough lens's findings 4 and 7 and the bound-breaker lens's F7.

### [MEDIUM] A pre-upgrade run recorded on `default` resumes on `~/.claude`

**Location:** `_lym/discussion/decision-record.md:138`
**Issue:** D1's "every launch" and D9's resume rule disagree for task runs, and D12 covers only the orch.

### [MEDIUM] Pre-change sessions are never counted

**Location:** `_lym/discussion/decision-record.md:110`
**Issue:** Their stored status line has no `--launch`, so they are never active, and a sample they append may hold zero active launches. Merged from the interactions lens's findings 6 and 11 and the bound-breaker lens's F8.

### [MEDIUM] D13's bound misstates what it changes

**Location:** `_lym/discussion/decision-record.md:190`
**Issue:** Inheriting beams' orchs move with the prime, and the task_account write freezes an inherited value. Merged from the bound-breaker lens's F12, the interactions lens's finding 10 and the walkthrough lens's finding 11.

### [MEDIUM] D13's relaunch ends its own caller

**Location:** `_lym/discussion/decision-record.md:188`
**Issue:** The orch runs the verb in its own session, and the record does not name the process that outlives it to finish the relaunch.

### [MEDIUM] The walk's rename step does not reach the entry `account` field

**Location:** `_lym/discussion/decision-record.md:32`
**Issue:** `internal/hubreconcile/doc.go` names the step as renaming values in `run_settings` and walked worktrees' beam.yaml only.

### [MEDIUM] The seven_day acceptance case pins nothing

**Location:** `_lym/discussion/decision-record.md:246`
**Issue:** With its own figures the first run forecasts 90%, past the 85% target, and the clause names no expected admit or refuse. The five_hour case checks: 50 + 8×4 = 82% admits, and 50 + 16×4 = 114% refuses.

### [MEDIUM] The T7 skew is the parent's call

**Location:** `_lym/discussion/decision-record.md:234`
**Issue:** D1's walk renames on every walk and does not wait for other machines' builds. The Open risks line names that skew correctly, and the order between this task and T7 is a call between two board entries, so it goes to the parent.

### [LOW] D9 miscounts the moving resumes

**Location:** `_lym/discussion/decision-record.md:139`
**Issue:** D12 and D13 also move a resume.

### [LOW] D1 does not say what a legacy number above 26 reads as

**Location:** `_lym/discussion/decision-record.md:31`
**Issue:** No letter exists past `Z`, and a machine map can send the read letter to another number.

### [LOW] D2's seed skips register's refusal

**Location:** `_lym/discussion/decision-record.md:49`
**Issue:** A directory linked to `~/.claude` is seeded as a registered account.

### [LOW] D2 places the registry in a directory lymdirs reserves

**Location:** `_lym/discussion/decision-record.md:42`
**Issue:** `internal/lymdirs/dirs.go` documents the hubs directory as holding nothing else.

### [LOW] rate_span has no upper bound

**Location:** `_lym/discussion/decision-record.md:126`
**Issue:** A span longer than the 24-hour pruning age averages over samples that are already gone.

### [LOW] The seam constraint omits machine start and beam-up

**Location:** `_lym/discussion/decision-record.md:219`
**Issue:** D5 and D12 read Claude account state outside the engine, and the constraint names neither.

### [LOW] D7 leaves the status line's account form and the no-hub call open

**Location:** `_lym/discussion/decision-record.md:103`
**Issue:** A login session started outside a hub runs a status line that `RecordStatusLine` refuses today.

### [LOW] D1's unset rests on an uncited tool fact

**Location:** `_lym/discussion/decision-record.md:29`
**Issue:** The `.claude.json` behaviour is pinned only in a code comment that the record does not cite.

### [LOW] Question ledger drift

**Location:** `_lym/discussion/support-log.md:86`
**Issue:** Q4, Q6 and Q12 still state the pre-lens-review answers.

### [LOW] The Review criteria miss changed doc statements

**Location:** `_lym/discussion/decision-record.md:255`
**Issue:** The PATTERN background changes and the claudeengine doc's account passage are left for the reviewer to infer.

### [NIT] A note sits among the rejected alternatives

**Location:** `_lym/discussion/support-log.md:73`
**Issue:** The 0.16-points-a-minute line is a fact from the board entry, not an alternative.

## Rejected

- The bound-breaker lens's F5 part on a stale directory whose login was abandoned: D3 already refuses a launch on an account whose directory holds no login, so only the `~/.claude` link case is kept.
- The existing-paths lens's point that the D1 walk never renames row values: the row is a machine-local cache that F1's fix reads as no pin, so its stale value needs no rename.
- The bound-breaker lens's F2 part that the rename runs only after a committed hub-wide write: `internal/hubreconcile/doc.go` states the value rename runs on every walk, so only the missing `account` field is kept.
- D4's login-check skip and D1's legacy letter counting as listed: both are bounded (by the registry, and by the walk adding the letter), so they need no finding.

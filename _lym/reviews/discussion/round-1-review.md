---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:98
    summary: "The parent's added entry 'Accounts are registered per hub' is not folded in: D4 says a fixed number needs no listing, D1, D5 and D10 accept any number whose directory holds a login, D7 records readings for unlisted numbers, D4's transcript search reads every ~/.claude-account<n> on disk, and the D4 and D7 criteria pin the unlisted cases, so an entry naming 2 on a hub that registers only 1 runs under account 2."
    fix: "In D4, replace 'A fixed number needs no listing.' with: the numbers `claude.accounts` lists are the hub's registered accounts (the machine layer is already per hub, `configengine.MachineFile` under the hub's board); a fixed number must be listed, and `auto` picks among all of them. In D1, add: `lym board upsert` and `lym board promote --account` refuse a number the hub's `claude.accounts` does not list on the writing machine, naming `lym config claude --layer machine` to register it. In D5, add the same check to the resolution, so an unregistered number stops the Worktree-Create row and refuses a launch, naming the registration command; say D6's launch resolution runs it too. In D10, `set` refuses an unregistered number the same way. In D7, `lym claude statusline` records readings for `default` and listed numbers only. In D4, the transcript search covers `~/.claude` and the listed numbers' directories only. In Acceptance criteria: drop the 'unlisted ~/.claude-account3' case from the D4 criterion and the 'unlisted 3' case from the D7 criterion; add to the D1 boardcli criterion that `upsert` and `promote --account` refuse `3` on a hub listing only `1` and `2`, naming the way forward; add to the D5 battencli criterion that an entry naming an unregistered number stops the creation naming the registration command; add to the D10 criterion that `set 3` is refused there. Name the new refusals in the `PATTERN-refusal-way-forward` constraint bullet."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:101
    summary: "D4's one named way forward, `lym config claude --layer machine --unset accounts account_pins`, fails on a machine file holding only one of the two keys: `yamlengine.RemoveKeys` refuses a missing key and `configengine.Unset` writes nothing, so the refusal stays and every Claude launch stays refused (PATTERN-refusal-way-forward)."
    fix: "In D4, change the refusal's message to name `lym config claude --layer machine --unset` with only the retired keys the refused file holds, which the load check has already read, and state that `Unset` refuses a key the file lacks (`internal/yamlengine/layers.go` `RemoveKeys`, `internal/configengine/set.go` `Unset` doc). In the D4 claudeengine criterion, add a file holding the old `accounts` list without `account_pins`: the message names `--unset accounts` alone, and running it clears the refusal."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:181
    summary: "D9's bound on the deadline-free wait is false: the wait runs to the reset `usageLimitResetsAt` parses from the limit's own text, which has no cap and resolves a dated clause into the next year, while the window-length cap lives only in `parseStatusLine` and never touches that reset."
    fix: "In D9, replace the Bound sentence with a cap the wait applies itself: the wait ends at the limit's stated reset or `usageLimitFallback` after the limit, whichever applies, but never later than the longest window's length, seven days, after the limit was read; a stop or pause of the run still ends it. Drop the status-line clause. Cite the uncapped parse (`internal/shuttleengine/claudeengine/usagelimit.go`, `usageLimitResetsAt`). In the D9 shuttleengine criterion, add a limit whose stated reset is a year out: the fake-clock run re-sends the turn seven days after the limit."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:177
    summary: "D9's fixed-account wait covers only the held turn-end path: a usage limit that ends the skill-load turn goes through `switchAtLoadLimit`, whose false switch leaves the turn end to the load hold, which counts it as an API error, so a fixed-account run started while its account is limited fails instead of waiting."
    fix: "In D9, state that the start path waits too: a usage-limited load turn whose switch answers false is held without counting until the same capped reset as the Wait path, then the load turn is sent again (`internal/shuttleengine/accountrelaunch.go`, `switchAtLoadLimit`; `internal/shuttleengine/loadturn.go`). Move the third Notes bullet's pointer to cover both sites. Add to the D9 shuttleengine criterion: a fixed-account run whose load turn ends on a usage limit is neither counted nor failed before the reset, and is sent again after it."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:196
    summary: "D10 claims the strand-slug refusal means no run's agent moves a worktree off its account, but the check reads `LYM_STRAND_NAME`, which an agent can unset in its own shell (`env -u LYM_STRAND_NAME lym claude account set 2`); the check it copies says it guards a mistaken write, not a determined one, and D10 states no bound."
    fix: "In D10, replace 'so no run's agent moves a worktree off its account' with the bound: the refusal reads `LYM_STRAND_NAME` and stops a mistaken call from a run's agent; an agent that unsets the variable can still move its task worktree, and only among the hub's registered numbers, since `set` refuses an unregistered one (F1). Say the same of D1's caller check where it says who may change `account`."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:61
    summary: "D2 passes over a beam whose worktree is not on this machine, so for `beam.account` a task under a beam bound to 1 silently resolves an ancestor's value such as P0's `auto` or 2, a fallback the entry's hard rule and D5's 'No path falls back' forbid."
    fix: "In D2's beam bullet, add: for `beam.account`, a beam whose worktree is not on this machine stops the resolution with an error naming the beam, and the way forward is to set `account` on the task's own entry or to make the beam's worktree on this machine; the other per-task keys keep the pass-over. In the D2 hubgeom criterion, change the 'beam absent on this machine' case to pin the pass-over for `beam.autonomy` and the refusal for `beam.account`."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:115
    summary: "D5 never says when a row is dropped: today's pick prunes the entry of every worktree the hub no longer holds, that prune goes with the pick, so a torn-down task's row outlives it and a re-run worktree with the same slug cannot tell a rebuild that keeps its row from a new worktree and inherits a stale account."
    fix: "In D5, state which path drops a row, the pair's teardown or worktree removal, and that worktree creation for a new worktree, as against a rebuild of an existing pair, writes a fresh row from the entry's current value (`internal/shuttleengine/claudeengine/accountkeeper.go`, the prune in `PickAccount`). Add to the D5 battencli criterion: a rebuild keeps its row, and a new worktree under a slug whose old row survives writes its row from the entry's current value."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:165
    summary: "D8's take-the-earliest-block-end rule applies only at worktree creation, so an `auto` pick at a launch (D6, D5's launch fill) or at D10's `set auto` with every candidate passed over has no stated outcome and could stop the resolution, refusing an orch launch while every account is limited."
    fix: "In D8, state that every pick but D9's switch, at worktree creation, at a launch and at `set auto`, takes the candidate whose latest block ends first when every candidate is passed over, and that only D9's switch, which excludes the launched account, leaves the worktree waiting. Add to the D8 criterion: a launch pick with every candidate blocked takes the earliest block end."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:268
    summary: "Several behaviors the Decisions require have no acceptance criterion: D9's run deadline not ending the wait and a stop or pause ending it, D5's rebuild keeping its row, D10's next launch copying the transcript into the new account's directory, D2's moved task reading the new project's chain, and D1's run profile refusing `beam.account`."
    fix: "In Acceptance criteria, extend the D9 shuttleengine criterion with a run whose deadline passes during the wait and does not end, and a stop during the wait that ends the run. Extend the D10 claudeengine criterion with a launch after `set` that copies the transcript into the new account's directory. Extend the D2 dobbyengine criterion with a task moved to another plain project reading that project's value. Extend the D1 boardcli criterion with a run profile whose settings set `beam.account`, refused naming the `account` field. The D5 rebuild case is added under F7."
  - id: F10
    severity: LOW
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:207
    summary: "D11's `--text` shows the value D2 resolves and adds the row's account only for an `auto` row, so after a fixed entry changes past Worktree-Create it shows the new number while the run still runs under its row's old account."
    fix: "In D11, change the added part to: for a task whose worktree on this machine has a row, `--text` adds the account the row runs under whenever it differs from the resolved value or the row says `auto`. Extend the D11 criterion with a fixed entry changed after its row was written."
  - id: F11
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:183
    summary: "D9 calls D6 and D10 operator-driven, but D6's path follows `beam.account` in a beam's `beam.yaml`, which a beam's orch can set, and D1 lets a beam's orch set `account` under its beam."
    fix: "In D9, replace 'two operator-driven paths' with: two deliberate setting changes, D6's resolution of a changed project value, which the operator, the hub orch or a beam's orch within its beam makes, and D10's `set`."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:114
    summary: "D5 says the old `worktrees` map is kept so an older build still reads its own entries, but an older build beside the new one refuses the machine file's new `claude.accounts` map shape through `ValidateMachine`, so it launches nothing whatever the account file holds."
    fix: "In D5, replace 'so an older build still reads its own entries' with 'so an older build's account file still decodes; an older build refuses the new `claude.accounts` shape in the machine file, as D4's refusal of the old shape does the other way' (`internal/configengine/layers.go`, `ValidateMachine`)."
  - id: F13
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:103
    summary: "D4's new transcript search drops the env module's `CLAUDE_CONFIG_DIR` that today's search covers, so a session launched before the landing under such a directory loses its transcript at resume and restarts fresh, and the record does not say so."
    fix: "In D4, add after the transcript-search sentence: a session launched before this change under an `env.vars` `CLAUDE_CONFIG_DIR` is searched in the directory its `account.json` records (`internal/shuttleengine/claudeengine/transcriptread.go`); or state that such a session resumes fresh."
  - id: F14
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:148
    summary: "D7 records the account by value from now on, but an `account.json` written before the landing names an old account such as `work`; D9's `SwitchAccount` then records a block under a name no account has and excludes nothing, and the record is silent on reading it."
    fix: "In D7, add: a recorded account that is neither `default` nor a positive number reads as no recorded account, so D9 records no block and the run waits."
  - id: F15
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:196
    summary: "D10's refusal names the hub orch as the way forward, but `set` writes the row of the worktree it runs in and is refused in the prime, the hub orch's directory, and D10 names no route to a task worktree."
    fix: "In D10, make the refusal's way forward name the route: the operator or the hub orch runs `lym claude account set <value>` in the task's worktree, for example with `env -C <worktree>`."
  - id: F16
    severity: LOW
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:279
    summary: "The Open risks line and the support log's open Q11 leave a cut-over only the parent can accept: once this lands, every Claude launch on a machine whose machine file still holds the old keys is refused until the operator runs D4's `--unset`, the orch on neve included; neither added entry settles it."
    fix: "For the parent: either accept the cut-over as recorded, with the operator rewriting each machine file right after the deploy, or rule that the claude engine reads the old keys as absent with a warning naming the `--unset` until the operator removes them. Record the ruling with `lym loom decision add`."
  - id: F17
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:120
    summary: "D5 states that on darwin the login lives in the keychain without its pin; the existing code and test pin it."
    fix: "In D5, end the darwin sentence with its pin: today's `loggedIn` counts every darwin account for that reason, pinned by `internal/shuttleengine/claudeengine/accountpick_test.go`."
---

### [BLOCKING] The per-hub registration entry is not folded into the Decisions

**Location:** `_lym/discussion/decision-record.md:98`
**Issue:** The parent's added entry rules that a hub uses only the numbers it registers, and that an unregistered number never runs. D4 says "A fixed number needs no listing". D1, D5 and D10 check only the form of the value and the login in its directory. D7 records readings "listed or not". D4's transcript search reads every account directory on disk. The D4 and D7 criteria pin the unlisted cases. A hub registering only account 1 would run an entry naming 2 under account 2. Found by the interactions and walkthrough lenses and by the handler.

### [BLOCKING] D4's way forward fails on a file holding one of the two keys

**Location:** `_lym/discussion/decision-record.md:101`
**Issue:** `yamlengine.RemoveKeys` adds every key it cannot remove to a missing list and returns "no key ... in the file" (`internal/yamlengine/layers.go:469-475`). `configengine.Unset` then writes nothing (`internal/configengine/set.go:124`). A machine file with the old `accounts` list and no `account_pins`, the common case, stays refused after the operator runs the command the refusal names. The D4 criterion pins only the message.

### [MEDIUM] D9's bound on the deadline-free wait is false

**Location:** `_lym/discussion/decision-record.md:181`
**Issue:** The reset comes from `usageLimitResetsAt` (`internal/shuttleengine/claudeengine/accountswitch.go:50`), which resolves a dated clause "in the timestamp's year or the next" and applies no cap. The window-length cap is applied only by `parseStatusLine` (`accountverbs.go:223`) to status-line readings. A run on a fixed account can therefore wait close to a year with its deadline suspended.

### [MEDIUM] The start path does not wait on a fixed account

**Location:** `_lym/discussion/decision-record.md:177`
**Issue:** `switchAtLoadLimit` (`internal/shuttleengine/accountrelaunch.go:33-55`) documents that a turn end it does not switch is left to the load hold, which counts it. D9 adds the wait only beside `switchAccountAtLimit` on the Wait path.

### [MEDIUM] D10's strand-slug refusal overstates its guard

**Location:** `_lym/discussion/decision-record.md:196`
**Issue:** The caller check D10 copies reads `LYM_STRAND_NAME` from the environment (`internal/boardcli/runsettings.go:178`). Its own doc says it "guards a mistaken write, not a determined one" (`runsettings.go:24-25`). The record promises more than that against the operator's hard rule and states no bound.

### [MEDIUM] A beam absent on this machine is passed over for `beam.account`

**Location:** `_lym/discussion/decision-record.md:61`
**Issue:** The pass-over suits the other per-task keys. For the account it is a silent fallback to an ancestor's value, which D5 and the entry's hard rule forbid.

### [MEDIUM] D5 never drops a row

**Location:** `_lym/discussion/decision-record.md:115`
**Issue:** The prune of absent worktrees lives in the pick that D5 removes. Without a stated drop, a re-run under the same slug looks like a rebuild and keeps a stale account.

### [MEDIUM] D8's all-passed-over rule covers creation only

**Location:** `_lym/discussion/decision-record.md:165`
**Issue:** D6's launch pick, D5's launch fill and `set auto` meet the same case and have no stated outcome.

### [MEDIUM] Required behaviors lack acceptance criteria

**Location:** `_lym/discussion/decision-record.md:268`
**Issue:** No criterion covers D9's deadline and stop bounds, D5's rebuild keeping its row, D10's transcript copy, D2's moved task, or D1's run-profile refusal. Each is a behavior a test can check, so a reviewer of the landed change would have to infer it.

### [LOW] `--text` misreports a fixed row changed after creation

**Location:** `_lym/discussion/decision-record.md:207`
**Issue:** The entry's purpose is to show which account a run uses. After a post-creation change, the resolved value and the row's account differ.

### [LOW] D9 calls the paths that change a fixed row operator-driven

**Location:** `_lym/discussion/decision-record.md:183`
**Issue:** A beam's orch also drives D6's path, through the beam's `beam.yaml` and D1's beam-orch allowance.

### [LOW] D5's older-build claim holds for the account file only

**Location:** `_lym/discussion/decision-record.md:114`
**Issue:** `ValidateMachine` refuses a changed shape (`internal/configengine/layers.go:367-369`), so an older build refuses the new machine file.

### [LOW] Old `env.vars` config directories leave the transcript search

**Location:** `_lym/discussion/decision-record.md:103`
**Issue:** Today's search includes the env module's `CLAUDE_CONFIG_DIR` (`transcriptread.go:38-39`). The new list drops it without saying so.

### [LOW] Old `account.json` names are unread

**Location:** `_lym/discussion/decision-record.md:148`
**Issue:** A run spanning the landing carries a name-valued record that D9 would misread.

### [LOW] D10's hub-orch way forward has no route

**Location:** `_lym/discussion/decision-record.md:196`
**Issue:** `SetAccount` writes the row of the worktree it runs in (`accountverbs.go:68-80`), and `set` is refused in the prime.

### [LOW] The cut-over refusal is the parent's to accept

**Location:** `_lym/discussion/decision-record.md:279`
**Issue:** Q11 is open for the parent and no added entry answers it. Whether every Claude launch on an un-migrated machine, the orch on neve included, may be refused until a manual rewrite is an operator call, not a choice the writer can make.

### [NIT] The darwin keychain fact is unpinned in the record

**Location:** `_lym/discussion/decision-record.md:120`
**Issue:** The fact holds (`accountpick.go:50`, `accountpick_test.go:180`), but the record states it without its pin.

## Rejected

- Bound-breaker's note that D4's `--unset` message is new code, not existing behaviour: the record already presents it as new, so there is no defect.
- Relocation in D1, D2 and D9: each Decision's text carries requirements the plan writer needs, and D9's citation of `retryAPIError` is short rationale. No move is warranted.
- Deferred research on `dobbyengine.LookupPlanAhead` and the dobby tick: D2 states the chain's first place and its one board read, and the Notes bullet is an optional hint. No fact is left for Plan to find out.
- Board-entry rules: no Decision edits this task's own entry, files a task or promotes a note. The Open risks landing line is operator advice, not a filing.
- The second added entry, "Every session shows the account line": D7 and D13 already run and record the line on `default`, so no Decision contradicts it.

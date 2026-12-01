---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:109
    summary: "The parent's added entry 'Old account keys read as absent with a warning' is not folded in, and it cannot work as D4 stands. D4 (lines 109-112), Constraints bullet 2 (line 291), the D4 criterion (line 320), Open risks (lines 308-309) and support-log Q11 all still say the old file is refused. The refusal also happens earlier than D4 says, in configengine: readLayers runs ValidateMachine on the machine file before the claude engine reads a key (internal/configengine/layers.go:511-517). That check refuses an old list under a template that now holds a map at `accounts` (layers.go:367-369), and refuses `account_pins` once the template drops it (layers.go:363-365). RetiredKeys cannot cover `accounts` while `accounts` stays a live key (layers.go:211-223, 357-362), because a retired `accounts` would exempt the new map too. So as written, every Claude launch on a machine that still holds the old keys is refused. D5's and D10's way forward, `lym config claude --layer machine`, also fails while the old list remains, because setEntries validates the merged file (internal/configengine/set.go:151-177)."
    fix: "Fold the added entry into the record by making each of these changes. (1) Give the new map from account number to `windows` a new key name, for example `claude.registered_accounts` (new), and use that name wherever the record says `claude.accounts`. (2) In D4, replace the sentences from 'A machine file still holding the old list shape...' through 'so the message never names a key the file does not hold.' with this: the old `accounts` and `account_pins` join the claude spec's `RetiredKeys` as `CategoryMachine`, so `ValidateMachine` admits them with no shape check and no loader reads them (`internal/configengine/layers.go` `ValidateMachine`, `retiredCovering`; `internal/shuttleengine/claudeengine/config.go` `ConfigSpec`). When the machine file holds either key, the claude engine's load logs a warning naming `lym config claude --layer machine --unset` with only those of the two keys the file holds, and the launch goes on. Keep the existing sentence that `Unset` refuses a key the file lacks. (3) Replace the Auto-mode assumption 'D4: claudeengine's accounts key keeps its name as a map from number to windows' with the new key name. (4) Rewrite Constraints bullet 2 as: the machine layer is never reconciled, so the retired keys stay until the operator's `--unset`, and until then they read as absent with a warning. (5) In D5 line 126, drop 'as D4's refusal of the old shape does the other way'. (6) Rewrite the D4 claudeengine criterion. It should pin: a launch with the old `accounts` list and `account_pins` in the machine layer proceeds as if neither were set and logs a warning naming `--unset accounts account_pins`; a file holding the old list alone names `--unset accounts`; and `lym config claude --layer machine --set` of the new key succeeds while the old keys remain. (7) Delete the Open risks bullet (lines 308-309) and leave `- None.` under the heading. (8) In support-log.md, mark Q11 resolved by the parent's added entry. Unverified: that `configengine.LoadOrTemplate` passes an admitted retired key in the machine layer through to the resolved document without a refusal. I read `ValidateMachine` and `readLayers` only, not the stacking and template fill."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:132
    summary: "The registration check runs only when a value is resolved, never on the account an existing row names. A worktree can therefore keep running under a number the hub has since unregistered, which breaks the added entry 'Accounts are registered per hub' ('it never runs under that account'). D5's launch fill runs only for a worktree with no row, and only a launch writes rows (D7). D6 keeps an `auto` row's current account without checking it. D4 line 113 even keeps transcript search for 'a row whose number was later dropped from the list'. Concrete case: a hub registers 1 and 2, and a task row or the prime's `auto` row holds 2. The operator removes 2 so the hub cannot reach that account. Every later launch of that worktree still exports ~/.claude-account2."
    fix: "Make each of these changes. (1) In D5, after the sentence 'A number the hub's `claude.accounts` does not list stops the resolution...', add: every launch also checks the account its row names against the hub's list. A fixed row whose account the list no longer holds refuses the launch, with the same ways forward: D10's `set` for a task worktree, `beam.account` in `beam.yaml` for the prime or a beam, or registering the number with `lym config claude --layer machine`. An `auto` row whose account the list no longer holds re-picks per D8 and rewrites the row. (2) In D6, add that an `auto` row keeps its account only while the hub lists that account. (3) In the D5 claudeengine criterion, add: a launch whose fixed row names `2` after `2` is dropped from the list is refused, naming `lym claude account set` and `lym config claude --layer machine`, and an `auto` row on a dropped number re-picks a listed one. (4) In the D6 criterion, add: a prime `auto` row on a dropped number re-picks."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:204
    summary: "D9 promises that the run's deadline does not end the usage-limit wait, but a caller one hop out bounds the run with its own deadline. sheddriver's tackler records `Deadline: now.Add(settings.Timeout)` and extends it only by hub pause time (internal/sheddriver/tackler.go:249, concludeWait and extendDeadlineByPausedTime). On re-entry it reads its marker and, once the marker deadline has passed, calls StopStrand with CauseTimeout (tackler.go:167-168). D9 says a stop ends the wait. So a tackler on a fixed account whose waiter is re-entered during a limit of hours is stopped and handed back, where D9's purpose says it should wait for the reset."
    fix: "In D9, after 'The run's deadline does not end it during the wait.', add: a caller that bounds a run by a deadline of its own extends that deadline by the usage-limit wait, as sheddriver's tackler already extends it by paused time (`internal/sheddriver/tackler.go`, `concludeWait`, `extendDeadlineByPausedTime` and the marker check on re-entry). Add a tier0 sheddriver criterion: a tackler whose run waits on a fixed account's usage limit past its timeout is neither stopped nor handed back, before the reset or on re-entry. Unverified: whether any shed caller other than the tackler bounds a shuttle run with a deadline of its own. I read only tackler.go."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
    answer: "Settled by the parent's added entry 'Old account keys read as absent with a warning'. Folding that entry into the record is this round's F1."
  - id: F17
    status: resolved
---

### [BLOCKING] The old-keys ruling is not folded in, and configengine refuses the old shape before the claude engine sees it

**Location:** `_lym/discussion/decision-record.md:109`

**Issue:** The parent ruled that a machine file still holding the old `accounts` list or `account_pins` never refuses a launch.
The record still says it does, in five places: D4, Constraints bullet 2, the D4 criterion, Open risks and Q11.
Folding the ruling in also needs a mechanism the record lacks.
`configengine.readLayers` validates the machine file through `ValidateMachine` before any claude-engine code runs.
That check refuses the old list as a different shape, and refuses `account_pins` as a key the template lacks.
`RetiredKeys` would admit both, but only if the new map moves off the `accounts` name.
The interactions, walkthrough, existing-paths and bound-breaker lenses all raised this.
Interactions' Open risks and Q11 finding is folded in here.

### [BLOCKING] A row whose account the hub later unregisters keeps launching under it

**Location:** `_lym/discussion/decision-record.md:132`

**Issue:** The registration check runs only when a value is resolved, at creation, at a launch with no row, and in D6 for a fixed value.
A task's existing row, and the `auto` row of the prime or a beam, are never checked against the hub's current list.
So removing a number from the hub's list does not stop a worktree that already runs under it.
The parent's added entry forbids exactly that.

### [BLOCKING] The tackler's own deadline ends D9's wait

**Location:** `_lym/discussion/decision-record.md:204`

**Issue:** `sheddriver`'s tackler stops its strand once its own recorded deadline has passed.
It extends that deadline only for hub pause time.
A fixed-account tackler waiting out a usage limit is stopped and handed back when its waiter is re-entered past the deadline, so D9's "waits for the reset" fails there.

## Rejected

- interactions 2, the Open risks line and Q11 settled by the added entry: folded into F1, whose fix drops the line and resolves Q11.
- interactions 3, a `set` during D9's wait takes effect only after the reset: LOW. An incremental round raises new findings only at BLOCKING.
- walkthrough 2 and existing-paths F-c, a `SwitchAccount` that errors on a fixed row is not said to wait: LOW and below the incremental bar. The run ends rather than moving off its account.
- bound-breaker F4, an old account named with digits read as the new number: LOW and below the incremental bar.
- bound-breaker F5, the seven-day cap across a waiter restart: LOW and below the incremental bar.
- existing-paths F-b, `lym fabric prune --apply` leaves a row behind: LOW and below the incremental bar. D5's fresh row for a new worktree already covers re-use of the slug.
- existing-paths F-d, a pre-landing session's status line naming an old account errors until relaunch: LOW, display only, and below the incremental bar.
- Duplicates of F1, merged into it: walkthrough 1, existing-paths F-a and bound-breaker F3.

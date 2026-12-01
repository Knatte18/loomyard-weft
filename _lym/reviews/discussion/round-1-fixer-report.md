---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed board-write check reads the writing machine's list, but runs resolve against the owner machine's list (PATTERN-owner-machine), and registering on a non-owner machine would open the account the added entry forbids. D1 checks only when the writing machine is the owner, names using a registered number before registering, and leaves other writes to D5. D5's launch refusal also names moving off the number. Everything else in the proposal was made as written."
  - id: F2
    disposition: fixed-differently
    reason: "The proposal says 'only the retired keys the refused file holds', but `accounts` is not retired; it keeps its name with a new shape, so a file holding only the old list would get a message naming no key. D4 names the keys of the two, an old-shape `accounts` and `account_pins`, that the file holds."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "D1's bound no longer says 'only among registered numbers', because after F1's owner-machine change a write from another machine is not checked at the write. It says D5's registration check stops an unregistered number before it runs. D10's bound was made as proposed."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "'the run waits' holds only for a fixed row. An `auto` row's switch with no launched account would exclude nothing and could pick the account that just hit its limit. D7 says a fixed row waits, and an `auto` row's switch takes the row's account as the launched account."
  - id: F15
    disposition: fixed
  - id: F17
    disposition: fixed
---

# Round 1 fixer-report — discussion

Every finding but the `decision` finding F16 is fixed in `_lym/discussion/decision-record.md`.
The support log's `## Review rounds` records the round.

## Changes

- F1: D4 makes the listed numbers the hub's registered accounts: a fixed number must be listed, and `auto` picks among all of them.
  D1's board-write check runs on the owner machine only and names its ways forward.
  D5 refuses an unregistered number at creation and at a launch, naming how to move off it or register it.
  D6 runs the same check, D10's `set` refuses an unregistered number, and D7's statusline records `default` and listed numbers only.
  D4's transcript search covers `~/.claude`, the listed numbers' directories and the directory a row names.
  The D1, D4, D5, D6, D7 and D10 criteria and the `PATTERN-refusal-way-forward` bullet are updated to match.
- F2: D4's message names only the old keys the file holds, and the record states that `Unset` refuses a missing key.
  The D4 criterion adds the `accounts`-only file.
- F3: D9's wait caps itself at seven days after the limit, citing the uncapped `usageLimitResetsAt`.
  The D9 criterion adds a reset a year out.
- F4: D9's start path waits on a usage-limited load turn. The Notes bullet names both sites, and a criterion is added.
- F5: D1 and D10 state the bound of the `LYM_STRAND_NAME` check.
- F6: D2 stops `beam.account`'s resolution at a beam absent on this machine, where a value is applied; readers show it as unresolved.
  The D2 hubgeom criterion is updated.
- F7: D5 names the pair's teardown as the path that drops a row, and says a new worktree writes a fresh row. A criterion is added.
- F8: D8's earliest-block-end rule covers every pick but D9's switch. The D8 criterion covers a launch pick.
- F9: the D9, D10, D2 and D1 criteria gain the missing cases.
- F10: D11's `--text` shows the row's account whenever it differs from the resolved value or the row says `auto`. The criterion is extended.
- F11: D9 names the two deliberate setting changes and who makes D6's.
- F12: D5's older-build sentence covers the account file only and states the machine-file refusal.
- F13: D4 searches the `config_dir` a pre-change `account.json` records.
- F14: D7 says how an unreadable recorded account is handled for fixed and `auto` rows.
- F15: D10's refusal names the `env -C <worktree>` route.
- F17: D5's darwin sentence cites `loggedIn` and its test.

No test was added or changed. The target is a decision record, so no change needed a red-check.

## Self-check

- fix-claims: no findings.
- fix-consistency 1 (MEDIUM) and fix-proposal 4 (LOW), D7's unreadable account against D9 for an `auto` row: fixed-differently in D7, as F14's reason says.
- fix-consistency 2 (LOW), D6 does not name the registration check: fixed in D6 and the D6 criterion.
- fix-consistency 3 (LOW), fix-proposal 3 (MEDIUM) and fix-way-forward 3 (LOW), effect of D2's beam refusal on readers: fixed in D2. The stop applies where a value is applied, and readers show the value as unresolved.
- fix-way-forward 1 (MEDIUM) and fix-proposal 1 (MEDIUM), D1 checks the writing machine: fixed in D1 and its criterion, as F1's reason says.
- fix-way-forward 2 (MEDIUM), registering is the only way forward for a dropped number: fixed in D5, which also names moving off the number.
- fix-proposal 2 (MEDIUM), "retired keys" leaves out `accounts`: fixed in D4, as F2's reason says.
- fix-proposal 5 (LOW), the transcript search drops an unregistered row's directory: fixed in D4.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round. F16 stays with the parent.

---
verdict: APPROVED
findings:
  - id: F1
    carries: F5
    severity: LOW
    class: decision
    location: _lym/landing/summary.md
    summary: The board entry names Claude Code's status line among the processes a refresh starts, and the diff leaves it polled; the record's ruling arbiter-r1-1469d0 keeps that narrowing, but the record holds no added entry, which this round's rules need to resolve a held finding.
    fix: Leave the code and the change description in place and defer this finding to the run's parent. Ruling arbiter-r1-1469d0 already keeps the narrowing to reed's tmux bars and files the board note reed-status-bar-followup-1469d0. The parent closes the finding on that ruling, or asks this run to push Claude Code's status line.
  - id: F2
    carries: F6
    severity: LOW
    class: decision
    location: _lym/landing/summary.md
    summary: The board entry asks for the load before and after with the same number of runs; the change description defers the after figure, which ruling arbiter-r1-458f2e accepts, but the record holds no added entry, which this round's rules need to resolve a held finding.
    fix: Leave the code and the change description in place and defer this finding to the run's parent. Ruling arbiter-r1-458f2e already accepts the missing after figure and files the board note reed-status-bar-followup-458f2e for a measurement once the binary is installed. The parent closes the finding on that ruling.
prior:
  - id: F1
    status: resolved
    answer: runBarPush watches both signals, sets pushed to nil on a discover signal's create or write, and drops from its pushed state every session whose roster entry number changed; the test pins both.
  - id: F2
    status: resolved
    answer: composeButtonRowLocked returns the anchor for a prime or beam place on every path after the context read, and pinButtonRowLocked pins it into both @lym_orch_dir and @lym_button_dir with no entries; a test row pins it.
  - id: F3
    status: resolved
    answer: barRoster.enter sends a token on entered, and runBarPush wakes on it within the floor; the test enters beam-b during a backed-off wait and expects its push at once.
  - id: F4
    status: resolved
    answer: TestAutonomyToggleWords_DrawsEachLevel pins each level's word against literals.
  - id: F5
    status: open
    answer: Ruling arbiter-r1-1469d0 settles the narrowing, but no added entry is listed, so the finding is carried for the parent to close.
  - id: F6
    status: open
    answer: Ruling arbiter-r1-458f2e accepts the missing after figure, but no added entry is listed, so the finding is carried for the parent to close.
  - id: F7
    status: resolved
    answer: The summary now states that only wall and CPU totals were taken and that the split is inferred.
  - id: F8
    status: resolved
    answer: enterSession logs a failed place read at Warn and keeps a reread closure; each discovery cycle reads it again and enters the session into the roster on success.
  - id: F9
    status: resolved
    answer: The orchDirOption comment now names only the autonomy click's directory change.
  - id: F10
    status: resolved
    answer: The rebuttal holds; internal/orchroute/runpost.go:93 also calls AutonomyQuietly, and the new doc states a reason true for both callers.
---

# Code review, round 2

The review range is `5bb86c1bd..HEAD`.
`lym gate test ./internal/reedcli ./internal/reedengine` ran on this tree: tier0, 1345 passed, 0 failed.

### [LOW] Claude Code's status line left polled, settled by a ruling but carried

**Location:** `_lym/landing/summary.md`
**Issue:** Carries round-1 F5.
Ruling `arbiter-r1-1469d0` keeps the narrowing, but this round resolves a held finding only on an added entry's title, and the record lists none.
The severity is lowered because the ruling settles the substance.

### [LOW] No after figure for the hub load, settled by a ruling but carried

**Location:** `_lym/landing/summary.md`
**Issue:** Carries round-1 F6.
Ruling `arbiter-r1-458f2e` accepts the gap, but the same rule on added entries keeps the finding open for the parent to close.

## Focus verdicts

**Recreated session or rebooted server.**
Not a defect.
Every boot touches the discover signal once the session is up (`touchDiscoverSignal`, `internal/reedengine/lifecycle.go:571`, after the has-session poll).
`runBarPush` watches that file with its own watch and sets `pushed = nil` on its create or write, so the next run sets `@lym_sync_status` and both session options again.
It ignores the remove event the discovery loop's consume makes.
A leave and re-enter between two wakes changes the session's entry number, and the run drops that session from its pushed state before it calls the push.
If a set fails because the session is not there yet, `PushBarState` leaves the field out of the state it returns, and the next run sets it again.
That run comes at the base cadence, since a run whose `pushed` was nil counts as changed.
The test pins both forget paths: a push with `knew: false` at 23 s, and `held: [loomyard]` at 24.5 s.
One case is not covered: when the bar push's watch cannot open, a same-name reboot inside one discovery cycle keeps its fields unset until one changes.
That path is logged at Warn and documented on `runBarPush`.

**First push after a roster entry, with the timer at its ceiling.**
At most `barPushFloor`, 1 s, after the previous run, and at once when that run was a second or more earlier.
`enter` sends a token on the buffered `entered` channel without blocking.
`runBarPush` selects on it and resets the timer to `max(Floor - since(lastRun), 0)`.
`snapshot` drains a token whose entry it already holds.
`go.mod` declares Go 1.26, so `timer.Reset` on a fired, undrained timer delivers no stale tick.
The test's `beam-b` push at 30 s, during a 10 s backed-off wait, pins it.

**Toggle clicks in a prime or beam session with no action-row buttons.**
Every drawn toggle runs in the anchor.
`composeButtonRowLocked` sets `orchDir` right after the context read and returns it on the shell, empty-entries, beam-lookup and empty-spec paths.
`pinButtonRowLocked` quotes it into both `orchDirWord` and `dirWord` when the row is empty.
So the slack and away clicks (`cd #{@lym_button_dir}`) and the autonomy click (`cd #{@lym_orch_dir} || exit 0`) change into the anchor.
The RC button, which needs `@lym_button_dir`, is then drawn in agent panes, as the change description says.
`TestPinButtonRowLocked`'s row `PrimeWithoutEntriesStillPinsItsDirectories` pins the pinned words.

## Rejected

- The watchdog's `readOrchDir` and the pin's `composeButtonRowLocked` read the button context independently.
  When only the pin's read fails, the watchdog can push slack and autonomy words to a session whose directory options are empty, and a click then runs `cd` with no word, into `$HOME`, and fails with the no-worktree refusal on the bar.
  This needs a transient context-read failure at pin time only, it loses no data, and this incremental round raises new findings only at BLOCKING, so it is not raised.
- The `allowedLongSleepers` entry for `internal/reedcli/barpush_test.go` loosens a guard, and the commit's `Loosened-Check:` trailer names it and gives a measured cause: the test runs on a `testing/synctest` fake clock and took 0.00 s.

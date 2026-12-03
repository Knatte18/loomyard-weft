---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/launchroom.go#ReserveLaunchRoom
    summary: The operator's agent session that `lym shuttle agent` starts in a task worktree on auto now waits for account room, silently behind a button click, though the board entry asks to hold launches inside a run and the diff's own doc says operator sessions do not wait
    fix: "In `ReserveLaunchRoom` (internal/shuttleengine/claudeengine/launchroom.go), return `admitted` at once, before any read, when `spec.ConfigRole == agentconfig.RoleAgent`; `agentconfig` is already imported in this package (statusline.go), and `RoleAgent` is set only by internal/operatoragent/spec.go:82. Add the case to the doc comment's list of launches admitted at once, and add a row `AnOperatorAgentSessionDoesNotWait` to the table in TestClaude_ReserveLaunchRoom (launchroom_test.go) with a task worktree on auto, `full` usage and a spec whose ConfigRole is agentconfig.RoleAgent, expecting admitted and nothing written. Unverified: whether any other operator-started session reaches `Runner.start` in a task worktree; `orchcli/start.go` StartSession callers were not traced to their worktree kind."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/run.go:677
    summary: Two fresh launches inside `start` never ask for account room, the fresh fallback after an interrupted resume fails and every retry attempt, so they settle on the auto pick's fallback account the goal forbids
    fix: "In `start` (internal/shuttleengine/run.go), move the `waitForAccountRoom(engine, spec)` call into the attempt loop, right before `r.launch(...)`, so it runs on every attempt with that attempt's spec; it already returns at once for a spec with ResumeSessionID set, so a resume attempt stays unheld and the fresh fallback and each retry ask. Keep `sweepOrphansOpportunistic` after the first wait as now (call the wait once before the sweep for attempt 1 and inside the loop only for attempts after the first, or keep the sweep before the loop and the wait inside it), and update the comment and the `start` doc line to say every fresh attempt waits. Extend TestRunner_Start_WaitsForAccountRoom only if a retry can be driven through the existing fake reed; unverified that the fixture exposes a died-before-first-input attempt."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/run.go:677
    summary: The pause is checked once before the account-room wait, so a launch admitted after an hours-long wait starts even when a pause began meanwhile
    fix: "In `start` (internal/shuttleengine/run.go), after `waitForAccountRoom` returns, call `r.waitWhileCovered(r.pause.Slug)` again and return its error wrapped as the first call's is; when that second wait held the start, ask for room again with `waitForAccountRoom` so the launch does not run on a reservation that lapsed during the pause (reservationLapse is ten minutes in claudeengine/forecast.go). Unverified: whether pauserecord exposes whether WaitUncovered held, since its Waiter API was not read; if it does not, ask for room again unconditionally, which an admitted worktree answers at once through its untaken reservation."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/launchroom.go:90
    summary: Two fresh launches asking concurrently in one worktree are both admitted on the first one's untaken reservation, so the second starts on the plain auto pick, and the shared per-worktree wait record drops the first's wait
    fix: "site not found — decide in `ReserveLaunchRoom` how a second concurrent ask in one worktree is told from a later ask of the launch that owns the untaken reservation. One way: have an admitted ask return the reservation id in `LaunchRoom`, carry it on the Spec to Prepare, and let `holdsPending` admit at once only a reservation no launch room answer handed out (dobby's run-start reservation), so a concurrent ask is judged and reserved on its own. Unverified: how often two fresh launches share a task worktree at once; the operator agent (see F1) is the one path read that does."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/reference/claude-accounts.md:278
    summary: The account-block description omits the new launch wait lines, and the ledger sentence at line 303 omits the launch waits the ledger now keeps
    fix: "In docs/reference/claude-accounts.md, add to the account-block bullet at lines 276-281 that it shows each launch waiting for account room, with its worktree, kind, refusing account, forecast and time waited; and change line 303's sentence to say the ledger also keeps reservations, a record of each pick and each launch waiting for account room, dropped three minutes after its last ask."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/launchroom_test.go:736
    summary: The expected reservation's Model is computed with modelKey, the helper ReserveLaunchRoom fills the field with, so that field passes by construction
    fix: "In launchroom_test.go:736 replace `Model: modelKey(\"opus\")` with the literal `Model: \"opus\"`. Unverified that the test still fails once ReserveLaunchRoom writes a wrong model."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/accountroom.go:74
    summary: A start held for account room takes no stop, so only killing the process ends a wait that can last hours
    fix: "In `waitForAccountRoom`, sleep through a wait that a stop can end, as the hold can: take a context from `start`'s caller or check the run's stop signal between asks, and return a refusal naming the stop. Unverified: which stop signal reaches a start before its strand exists; the change description lists the gap under To check by hand and the pause hold shares it, so if no such signal exists, raise it to the parent as accepted rather than build one."
---

The diff builds both Goal points: a fresh auto launch in a task worktree waits for account room before its run directory exists, and the account block lists each wait beside dobby's line.
`admitAndReserve` leaves `ReserveAccount`'s behaviour unchanged, the wait bookkeeping is bounded, and `launchWaitLapse` sits well above the one-minute ask ceiling.
No finding blocks: the gaps below are the hold's edges, not its core.

### [MEDIUM] Operator agent sessions wait for account room

**Location:** internal/shuttleengine/claudeengine/launchroom.go#ReserveLaunchRoom
**Issue:** `lym shuttle agent` reaches `Runner.start` through `StartSession`, and `ReserveLaunchRoom` checks only the worktree kind and the auto setting, so a status-bar agent button in a task worktree now hangs silently while no account admits. The verb already refuses a pause for that reason (agent.go:93-97), the board entry asks to hold launches inside a run, and docs/reference/claude-accounts.md:185 says operator sessions do not wait. Raised by the code-affected-set and code-scope lenses; merged here.

### [MEDIUM] The fresh fallback after a failed resume and each retry skip the wait

**Location:** internal/shuttleengine/run.go:677
**Issue:** The wait runs once before the attempt loop. The loop's switch to `freshSpec` after a resume that never came up, and each retry after attempt 1's Prepare took the reservation, launch fresh with no ask and settle by `settleRow`'s auto pick, which falls back to a refusing account.

### [MEDIUM] A pause that starts during the wait is not honoured

**Location:** internal/shuttleengine/run.go:677
**Issue:** `waitWhileCovered` runs before `waitForAccountRoom` and never again, so a launch admitted hours later starts under a pause, for example one a hibernate request set.

### [LOW] Concurrent launches in one worktree share one reservation

**Location:** internal/shuttleengine/claudeengine/launchroom.go:90
**Issue:** The `holdsPending` early return admits a second concurrent ask on the first ask's untaken reservation; the second Prepare then finds nothing to take. The change description's claim that two waiting launches cannot both start on room for one holds across worktrees but not within one.

### [LOW] The reference doc's account block and ledger text miss the waits

**Location:** docs/reference/claude-accounts.md:278
**Issue:** The account-block bullet lists every line kind but the new wait lines, and the ledger sentence at line 303 lists reservations and picks but not launch waits.

### [LOW] Tautological expected model in the launch room test

**Location:** internal/shuttleengine/claudeengine/launchroom_test.go:736
**Issue:** `modelKey("opus")` is the helper the code under test uses, so the expected value is derived the way the code derives it.

### [LOW] A held start takes no stop

**Location:** internal/shuttleengine/accountroom.go:74
**Issue:** `r.clock.Sleep` takes no cancel and no strand exists yet, so only a kill ends the wait. The pause hold has the same gap, and the change description names it under To check by hand, so this stays LOW.

## Rejected

- Keep-warm cap of PATTERN-daemon-wakeups for a wait an agent blocks on: not raised, since no caller was found where an agent's foreground call blocks on a shuttle start's wait, and the pause hold at the same point sets the precedent.

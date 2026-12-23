---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md:25
    summary: The change description reports an open gap for a driver on Codex, but no driver can start on Codex, and it says the DriverRecords doc names Codex, which it does not.
    fix: "In _lym/landing/summary.md, under ## Design decisions, replace the two-line bullet that starts \"The gap stays open for a driver on Codex\" with these lines: \"- The Codex engine leaves no beat, as its package doc says.\" and, indented as the bullet's continuation, \"This leaves no gap today: a driver requires forks and background wake, and a start on an engine that does not declare them is refused.\" Change no code."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:42
    summary: The blast radius says batten, but the diff also changes the status line command of every Claude run, so a mistake there breaks the status line and its account sampling in all of them.
    fix: "In _lym/landing/summary.md, under ## Merge danger, change the line \"**Blast radius:** batten\" to \"**Blast radius:** shuttle\". Both the changed status line command and the changed reading live under internal/shuttleengine."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/statusline.go:33
    summary: The doc of statusLineRefreshSeconds gives account sampling as the only reason for the interval, though it now also paces the session beat, so a longer interval chosen for sampling would silently reopen the liveness gap.
    fix: "In internal/shuttleengine/claudeengine/statusline.go, append two comment lines to the doc of statusLineRefreshSeconds, after \"so a session whose event-driven status line runs go quiet still samples its account.\": \"// It also paces the session beat,\" and \"// so it must stay shorter than the age at which a reader takes the beat as stale.\" Name no other package there. Leave the value as it is."
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/doc.go:290
    summary: The rename dropped the space after the comma in the list of files-only readers.
    fix: "In internal/shuttleengine/doc.go line 290, change \"ReadStrandSessionWrites,ReadSessionStates\" to \"ReadStrandSessionWrites, ReadSessionStates\"."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/battenshed/innerrun_halted_test.go:316
    summary: The comment on the sessionAt test field still calls the session reading a hook write, though it now also counts the beat the status line writes.
    fix: "In internal/battenshed/innerrun_halted_test.go line 316, change \"dates a hook write of a driver session this far\" to \"dates a write of a driver session this far\"."
---

The diff closes the gap the board entry names for every driver that can start.
No finding is above LOW, and none asks for a change in behavior.

### [LOW] The change description reports a Codex gap that cannot occur

**Location:** `_lym/landing/summary.md:25`

**Issue:** The bullet says the gap stays open for a driver on Codex.
`driverSpec` (`internal/loomcli/driverspec.go`) sets `ForkSubagents` and requires background wake.
`codexengine` has no `Supports` method, and `unmetRequirements` (`internal/shuttleengine/requires.go`) refuses such an engine at start.
The bullet also says the doc of `battenshed.DriverRecords` states this about Codex.
That doc speaks only of a session without a beat and names no engine.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:42`

**Issue:** `Claude.Prepare` puts the new `touch` prefix in front of the status line command of every Claude run, not only a driver's.
A mistake in that prefix would break the status line and the account samples it records in every such session.
`batten` covers only the consumer of the reading.

### [LOW] The refresh interval's doc leaves out its new duty

**Location:** `internal/shuttleengine/claudeengine/statusline.go:33`

**Issue:** The interval is 60 seconds and `shedverbs.DriverBeatStale` is 90 seconds, so the beat stays fresh only while the interval is the shorter one.
The constant's doc names account sampling alone.
`accountenv_test.go` pins the value 60 but gives no reason for it.

### [NIT] A space is missing in the package doc

**Location:** `internal/shuttleengine/doc.go:290`

**Issue:** The line reads `ReadStrandSessionWrites,ReadSessionStates`.

### [NIT] A test field comment still says "hook write"

**Location:** `internal/battenshed/innerrun_halted_test.go:316`

**Issue:** The diff reworded this claim in the production docs, since the status line now writes one of the files too, but left it in this comment.

## Focus questions settled

- **Scope.** The first paragraph of the goal is the request.
  The second quotes the ruling that left the work for this task, and its doc sentence was already in the tree.
  The diff delivers the request for Claude, and a Codex driver cannot start.
- **An open but idle driver.** It now reads as driving, and no recovery is lost.
  A pass over a running child reaches `runningStep`, which only reports state.
  The driver-dead notice reads strands and locks, and the idle stall reads session states; neither reads these records.
  For a halted child, a live strand already left the halt not quiet through its start hook.
  Once the strand is gone, the next pass dates the "no driver strand" marker after the last beat.
- **The timer premise.** It holds on Claude Code 2.1.357.
  During one tool call of 150 seconds in this review's own session, the status line's cache file was rewritten at 18:41:37 and 18:42:37, 60 seconds apart.
  The write before them was at 18:40:43.
  That session ran the status line command from before this change, so the run shows the timer and not the touch.
  The touch is covered by `statusLineRows`, and the settings entry by `TestPrepare_ExportsTheResolvedAccount`.
  Resumed and relaunched runs go through `Prepare` too, so they keep the beat.
- **The touch prefix.** With a missing directory, the shell form printed only the wrapped command's output and exited 0.
  No test covers a failed touch, and none is asked for: a failure there costs a probe pass and corrupts nothing.
- **The new file.** `ReadAgentActivity` does not read it.
  The orphan sweep reads the directory's own time, which a touch of an existing file does not move.
- **Tests run.** Tier 0 passed for `shuttleengine`, `claudeengine`, `battenshed`, `battencli` and `dobbyengine`, and tier 1 passed for `claudeengine`.

## Rejected

- A missing `Root-Cause:` trailer: the board entry is labelled an enhancement and asks for a new record, not a bug fix.

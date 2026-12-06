---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/battencli/overviewweave.go#weaverAgents
    summary: Weaver attempts are matched to sessions by strand name alone, but reed reuses a strand name once no strand holds it, so sequential attempts and batches all share one name and every attempt shows the same session's time and tokens, counted again per attempt in the batch and total sums
    fix: "In `weaverAgents`, stop keying sessions by name alone. Collect every session whose `Main.Name` equals the attempt's `StrandName` and pick the one whose `Main.Started` is at or after the attempt's `BeganAt` and before the `BeganAt` of the next attempt in `attempts` (any batch), taking the earliest such start. Leave the attempt with no session when none fits. Never let one session serve two attempts. Replace the fixture names `ly:t:weaver-01` and `ly:t:weaver-02` in `overviewweave_test.go` with one shared name across attempts of two batches, so the test pins the time-window match. Unverified: that `BeganAt` is stamped before the attempt session's first transcript line (read `internal/weaverengine/run.go` around line 460-494 before relying on it; if it is stamped after, widen the window's lower bound by the spawn's start)."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-tests
    location: internal/battencli/overviewweave_test.go:30
    summary: The new tests hand-write other modules' state and output (weaverengine.AttemptState, websterengine.State with runplan.BatchState, shuttleengine.SessionRead) and add countingTranscripts, a fake of the reader claudeengine fills in production, which PATTERN-test-stand-ins forbids a change to add; the two helper tests also test unexported helpers where Test economy asks for the surface
    fix: "In `TestWeaverAgents` and `TestWebsterAgents`, build the sessions as battencli's own `sessionFigures` and `transcriptFigures` values instead of `shuttleengine.SessionRead` through `sessionFiguresOf`. Build the Weaver and webster state by writing it with `weaverengine.SaveState` and `websterengine.SaveState` into `t.TempDir()` and reading it back with `weaverengine.LoadState` and `websterengine.LoadState`, never as a struct literal handed in. Fold both into one table-driven test over the two implementers. For `TestWeaveSessions_ReadsAgainOnlyWhatChangedOnceTheRefreshPasses`, either drop it (the cache guards nothing critical) or replace `countingTranscripts` with a wrapper that counts calls and passes each to the real reader from `shuttleengines.RecordReaders` over recorded transcripts. Unverified for that second option: that the Claude reader can be pointed at a temp config directory from a battencli test. With an empty board dir it reads `CLAUDE_CONFIG_DIR`, which needs `t.Setenv` and so a non-parallel test. No transcript kit exists under `internal/testkit`."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/battencli/overviewweave.go#websterAgents
    summary: A webster batch re-begun as a fork after a recovery carries its RecoverySessions, so the final status lands on the old recovery, the fork that finished the batch shows ended, and forks are listed before recoveries against the documented began order
    fix: "In `websterAgents` and `batchForks`, give the batch's terminal status to whichever agent began last, judged by each agent's `Start` (fork transcript start or recovery session start), and mark every other agent `ended`. Sort each batch's agents by `Start`, keeping an agent with a zero `Start` in record order after the timed ones, so the list matches `childWeave.Agents`' doc. Add a row to `TestWebsterAgents` for a batch of kind `fork` that holds one recovery session and a later fork, terminal `done`, expecting the later fork to carry `done`. Evidence: `internal/websterengine/beginbatch.go:442-462` carries `RecoverySessions` and `ForkTranscripts` onto the re-begun `Kind: \"fork\"` record."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: "The change description says `lym beam status` is unchanged, but its batch lines now gain a card-count cell and a `-` token cell, since `overviewBatchLines` always adds both and beam status builds DobbyRunCells with no session reader"
    fix: "In `_lym/landing/summary.md`, replace the bullet that says `lym beam status` is unchanged with: `lym beam status` builds `DobbyRunCells` without a session reader, so its batch lines gain the card count and an unknown `-` token cell but no agent lines and no token total."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1980
    summary: The runs-strand passage still says the overview draws each batch with its state, its time and its cards, leaving out the card count, tokens and agent lines the diff adds
    fix: "In `docs/overview.md` at lines 1980-1981, replace `then each batch with its state, its time and its cards.` with `with the tokens they used, then each batch with its state, time, card count, tokens and cards, and under it each agent that worked on it with its state, time and tokens.`"
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/overviewweave.go#websterAgents
    summary: After a master respawn the master line and the batch count total show only the session MasterSessionID names now; an earlier master session's own time and tokens drop out of both
    fix: "In `websterAgents`, also count the own tokens of every earlier master session: each session whose `Main.ID` equals a `SessionID` some batch record holds (`runplan.BatchState.SessionID`, the master that opened the batch) and that is not a recovery session. Add them to the master line's tokens and take the earliest such `Main.Started` as its start. Add a row to `TestWebsterAgents` in which batch 2's record carries `SessionID: \"old\"`, expecting the master's tokens to include `old`'s own."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/overviewweave.go#parse
    summary: A session not named live is reused while its own transcript's modification time and fork count stay put, so a Weaver attempt or webster recovery waiting on a running subagent shows frozen tokens until its own transcript is written again
    fix: "In `weaveSessions.parse`, also parse a session again when its kept figures belong to an agent that has not ended. The simplest form: have `resolveChildImplementer` pass as `live` the session ids of webster's running recovery and, for Weaver, have `read` re-parse every session whose kept `Main.Name` is the `StrandName` of an attempt with an empty `Outcome`. Extend the `live` parameter to accept names as well as ids, and document it."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: internal/battencli/overviewweave.go:30
    summary: "The master line is labelled with the nickname Merriam, while the help text, the doc comments and docs/overview.md call it webster's master session; the repository's instructions keep formal names in code, and websterengine calls the session Master"
    fix: "Set `weaveMasterLabel` to `master` in `internal/battencli/overviewweave.go`, and change the expected `Merriam` lines in `TestOverviewRunCells` and `TestWebsterAgents` to `master`."
---

### [BLOCKING] Weaver attempts all match one session by a reused strand name

**Location:** `internal/battencli/overviewweave.go#weaverAgents`

**Issue:** `weaverAgents` maps sessions by `Main.Name` and looks each attempt up by `StrandName`.
Reed names a strand through `agentname.NumberRole(role, held)` (`internal/reedengine/strand.go:246`), which returns the bare role whenever no held strand has it (`internal/agentname/agentname.go:314-327`).
Weaver's attempts run one after another, so each attempt's strand gets the same name once the last one is gone.
Every attempt of every batch then maps to whichever same-named session sorts last by session id.
It shows that one session's span and tokens, and the batch sums and the count line add them once per attempt.
The test hides this with distinct made-up names (`overviewweave_test.go:50-51`).

### [BLOCKING] New tests stand in for other modules

**Location:** `internal/battencli/overviewweave_test.go:30`

**Issue:** `PATTERN-test-stand-ins` says a test never hand-writes another module's state, records or output, and that no change adds such a stand-in.
The new tests build `weaverengine.AttemptState` (lines 49-53), `websterengine.State` with `runplan.BatchState` (lines 88-99) and `shuttleengine.SessionRead` values that `claudeengine.ReadSession` produces in production (lines 35-47, 77-87).
They also add `countingTranscripts`, a fake of the `TranscriptReader` seam that `claudeengine` fills through `shuttleengines.RecordReaders`.
Folded in from the same lens: `TestWeaverAgents` and `TestWebsterAgents` test two unexported helpers that feed one surface, which Test economy asks to cover in one broad test.

### [MEDIUM] A webster batch re-begun after a recovery shows the wrong agent finishing it

**Location:** `internal/battencli/overviewweave.go#websterAgents`

**Issue:** `begin-batch` carries `RecoverySessions` and `ForkTranscripts` onto a re-begun record of kind `fork` (`internal/websterengine/beginbatch.go:442-462`).
`batchForks` gives the batch status to the last fork only when the batch has no recovery sessions, and `recoveryOutcome` gives it to the last recovery whenever the batch is terminal.
The fork that finished the batch therefore shows `ended`, the stale recovery shows `done`, and forks are drawn before recoveries whatever their start times.

### [MEDIUM] The change description misstates `lym beam status`

**Location:** `_lym/landing/summary.md`

**Issue:** `internal/beamcli/status.go:111` builds `NewDobbyRunCells` with no session reader, and `overviewBatchLines` now always adds `overviewCardCount` and `overviewTokenCell`.
Beam status's batch lines therefore change: each gains a card-count cell and a `-` token cell.
The description says it is unchanged.

### [LOW] Second overview passage in docs/overview.md is stale

**Location:** `docs/overview.md:1980`

**Issue:** The runs-strand passage still describes the batch lines as state, time and cards only, while the module passage the diff updated describes the card count, tokens and agents.

### [LOW] Earlier master sessions vanish from the master line and the total

**Location:** `internal/battencli/overviewweave.go#websterAgents`

**Issue:** `MasterSessionID` is overwritten at each master spawn (`internal/websterengine/state.go:95-98`).
After a crash respawn the old master's forks still count under their batches, but its own tokens and time appear nowhere.

### [LOW] Tokens of a non-live session freeze while it waits on a subagent

**Location:** `internal/battencli/overviewweave.go#parse`

**Issue:** `LocatedSession.Modified` covers the session's own transcript only (`internal/shuttleengine/transcriptread.go:118`).
A Weaver attempt or webster recovery whose subagent runs leaves its own transcript unchanged, so `parse` keeps its old figures until that agent writes its own transcript again.

### [LOW] The master line carries a nickname

**Location:** `internal/battencli/overviewweave.go:30`

**Issue:** The overview prints `Merriam`, a nickname, while every piece of prose the diff writes calls it webster's master session.
`websterengine` calls it Master, and the repository's instructions keep formal names in code.

## Rejected

- code-scope, LOW scope, usage records not read: the entry asks to read what is recorded and add no new recording. The diff takes tokens from the transcripts that already hold them and gives a sound reason (a usage record lands only at session end and sums forks), so the outcome the entry asks for is met.
- code-correctness F4, cache never evicted: each entry holds only summed figures per session for a task worktree, so the growth over a pane's life is negligible and nothing reads a stale entry for a run outside Weave.

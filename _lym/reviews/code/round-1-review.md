---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/smoke_recordseedresume_test.go#TestRecordSeedStuck_ResumeRunsDiscussion
    summary: In the ReseededJacquard row the driver lym loom start spawned already has the run running at Discussion-Write before the resume, so the resume takes its already-running no-op and the post-resume wait passes on status written before it; the row passes with the resume deleted.
    fix: "In internal/loomcli/smoke_recordseedresume_test.go, add a field wantResumeMessage string to the tests struct, set to \"a Go driver was spawned\" on the Tapestry row and \"the run is already running\" on the ReseededJacquard row (the two success messages internal/loomcli/resume.go writes). After the resume's exit-code check, decode out with decodeEnvelope(t, []byte(out)) (package loomcli, internal/loomcli/renumber_test.go:161) and t.Errorf when envelope[\"message\"] != tt.wantResumeMessage. Unverified: that runLymVerb's combined output holds only the one JSON envelope on these runs; if decodeEnvelope fails on stray stderr lines, compare with strings.Contains on out instead. Then reword the test's doc comment so its re-seeded sentence says the start puts the driver to work on Discussion-Write and the resume succeeds over that running run as a no-op, instead of claiming that after the resume each run runs Discussion because of it."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: internal/loomcli/smoke_helpers_test.go#readRunStatus
    summary: readRunStatus moves to the shared smoke helper file although no tier-2 file calls it, so the summary's and commit 087b7073e's reason for the move, that files of both tiers now use the helpers, is false for it.
    fix: "Move readRunStatus, with its doc comment, from internal/loomcli/smoke_helpers_test.go back to internal/loomcli/jacquardrecord_integration_test.go, its only caller's file; that file still imports state, shedengine and shedrun. Keep the state and shedengine imports in smoke_helpers_test.go, since plantStuckAtRecordSeed still uses them. In _lym/landing/summary.md drop \"status-read\" from the sentence listing the moved helpers."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/smoke_helpers_test.go:4
    summary: The file header the diff rewrites still says the file carries the disjunction of its two users' tags, but the file has no build constraint and the repository's test-speed rule forbids tier tags.
    fix: "In internal/loomcli/smoke_helpers_test.go replace header line 4 (\"It spawns git and runs lym, so it carries the disjunction of its two users' tags.\") with \"It spawns git and runs lym, and holds no test function, so it names no tier.\""
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/smoke_test.go#waitForCurrentProducer
    summary: The new test's two calls kill no driver and set a 600-second startup window, yet the helper's fatal message names the row the test kills the driver on and its doc states the fixture's window is 2 seconds.
    fix: "In waitForCurrentProducer in internal/loomcli/smoke_test.go, end the t.Fatalf message at \"(last seen %q)\", dropping \"; the driver never reached the row this test kills it on\". In its doc comment, change \"The fixture's shuttle.startup_timeout_s is 2.\" to \"The fixture's shuttle.startup_timeout_s is 2 unless a test raises it.\""
---

The diff adds a tier-2 test that drives the two worktree ways forward of a run Stuck at Record-Seed through `lym loom resume`,
and moves the helpers it shares with the tier-1 file into `smoke_helpers_test.go`.
I ran it through `lym gate test --tier 2 ./internal/loomcli -- -run TestRecordSeedStuck_ResumeRunsDiscussion`; both rows passed in about four seconds.

Focus verdicts:

- Post-resume assertion: the Tapestry row is sound.
  The goto leaves the run paused (`internal/shedengine/goto.go:135`), so only the resume's driver spawn can make it running at Discussion-Write.
  The ReseededJacquard row is not, as F1 explains.
- Sequence against the entry: both rows follow the way forward `internal/loomshed/recordseed.go` renders, except that the test writes the tapestry seed with `seedGoRun` instead of `lym shed seed`, which the tier-1 test already does too.
  The batten-pair way forward has no goto or resume, and the summary says why the diff leaves it out (see Rejected).
- `holdDiscussionWriteRunning`: `shuttle` and `shed` are per-worktree modules, so the local layers apply to the driver the verbs spawn.
  The startup window is the shorter of the configured window and the time left until the run deadline (`internal/shuttleengine/wait.go:730`), which bears out the comment's claim that the row runs until the one-minute discussion deadline.
- Timing and teardown: `registerBootstrapTeardown` is registered before the first verb and kills the driver and the watchdog, then takes reed down.
  The waits are bounded at 30 seconds against a 60-second deadline.
  In the re-seeded row, the wait after start removes the race between a driver that holds the run lock and the next resume.
- Tier: the file opens with `tiergate.Require(t, 2)` and `tmuxBinaryPath`, has no build constraint, and so meets PATTERN-test-speed.
- Helper move: the bodies are unchanged apart from the constant's rename, and every tier compiles both files.
  The headers are covered by F2 and F3.

### [MEDIUM] The re-seeded row's post-resume check passes without the resume

**Location:** `internal/loomcli/smoke_recordseedresume_test.go#TestRecordSeedStuck_ResumeRunsDiscussion`

**Issue:** After `lym loom start` the row waits until Discussion-Write is running, which the start's driver writes.
The resume then finds a running run with its locks held and answers "the run is already running" (`internal/loomcli/resume.go`, the `StateRunning` branch).
The final `waitForCurrentProducer` returns on its first poll, on status the start produced.
Nothing reads the resume's envelope, so a resume that did nothing but exit 0, or no resume at all, passes.
The test's name and doc claim that the run shows Discussion-Write running as a result of the resume, and this row does not show that.
The summary admits the no-op; the code-tests lens raised the same defect.

### [LOW] readRunStatus moves without a tier-2 user

**Location:** `internal/loomcli/smoke_helpers_test.go#readRunStatus`

**Issue:** The new tier-2 file reads the status through `waitForCurrentProducer` and never calls `readRunStatus`.
Its only caller is `TestRecordSeedStuck_RecoveriesMoveTheRunOntoDiscussion` in `jacquardrecord_integration_test.go`.
The summary and the commit message give the reason for the move as both tiers' files now using the helpers, and that reason is false for this helper.

### [LOW] The helper file's header still claims build tags

**Location:** `internal/loomcli/smoke_helpers_test.go:4`

**Issue:** The diff rewrites lines 2 and 3 of the header and leaves line 4, which says the file carries the disjunction of its users' tags.
No file in `internal/loomcli` has a build constraint, and PATTERN-test-speed bars tier tags.
The header no longer describes the file.

### [NIT] waitForCurrentProducer's message and doc no longer fit its callers

**Location:** `internal/loomcli/smoke_test.go#waitForCurrentProducer`

**Issue:** A failed wait in the new test would report that the driver never reached the row the test kills it on, but this test kills no driver.
The doc says the fixture's startup window is 2 seconds, and the new test raises it to 600.

## Rejected

- code-scope F1, the batten-pair case left uncovered: the entry's idea sets out each case as goto, start where needed and resume, and the batten-pair way forward (`internal/loomshed/recordseed.go`) has neither goto nor resume. The summary states the omission as a design decision. I read the entry's gap line as background to the two cases it asks for, not a third case.
- code-affected-set F3, the summary naming `startup_timeout_s: 600` bare: the summary quotes the YAML line the layer file holds, which is the file's content, not a key named in prose.

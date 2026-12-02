---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/retrocli/cli.go#openBoard
    summary: "lym retro opens the board with the caller's StrandName but no IntakeListing, so an intake strand files and releases a task through it with neither the run-agent check nor the intake guard firing, the exact hole D5 exists to close"
    fix: "Make the intake guard's wiring one shared filler and use it in both boards opened with the caller's strand name. Add `IntakeRecordPath(location *lymcwd.Location) (string, error)` to internal/hubgeom/dobbygeom.go, returning filepath.Join(DobbyBeamDir(prime), lymdirs.IntakeRecordName) for the prime PrimeWithoutGit resolves (hubgeom already imports lymdirs and boardengine). Move boardcli's isIntakeStrand and readIntakeListing (internal/boardcli/intakestart.go) into internal/intakeagent as exported `IsStrand(name string) bool` and `BoardListing(recordPath string) func() (boardengine.IntakeListing, bool, error)`. Call them from boardcli's PersistentPreRunE in place of the local helpers, and in retrocli.openBoard after cfg.StrandName is set: when intakeagent.IsStrand(cfg.StrandName), resolve the record path through hubgeom.IntakeRecordPath(location) and set cfg.IntakeListing. Unverified: that intakeagent importing boardengine forms no import cycle; boardengine imports neither intakeagent nor boardcli today, but the transitive imports of shuttleengine were not read."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/intakeagent/agent_test.go#shuttleFake
    summary: "New hand-written stand-ins for shuttleengine and reed (intakeagent's shuttleFake, boardcli's recordShuttle) sit above the module that reaches the LLM session, which PATTERN-test-stand-ins forbids a change to add; the inventory already rules the same dobbyengine fake for removal"
    fix: "Replace the Shuttle-interface fakes with a real runner over the shuttlefake kit. Move boardcli's intakeShuttle adapter (internal/boardcli/intakestart.go) into internal/intakeagent as a concrete type built from a *shuttleengine.Runner and a shuttleengine.ReedOps, keeping its StrandLive over shuttleengine.LiveStrandsOf; boardcli builds it from battencli.ShuttleRunner and reedengine.New as today. In internal/intakeagent/agent_test.go and internal/boardcli/intakestrand_test.go, build the runner with shuttleengine.NewRunner(&shuttlefake.Reed{}, shuttlefake.EngineSet(&shuttlefake.Engine{}), dir, dir, shuttleengine.Config{RunDir: t.TempDir(), RunTimeoutMin: 60, StartupTimeoutS: 30, Agents: shuttlefake.Agents(t)}), as internal/websterengine/runlevel_test.go:328 does, and assert the spec through the engine's recorded Prepare input. Delete shuttleFake and recordShuttle. Unverified: that Runner.Start completes over shuttlefake within tier0's budget for this package, and what strand name the fake reed gives the started strand; the tests then take the name from the returned record, not a literal."
  - id: F3
    severity: BLOCKING
    class: decision
    origin: handler
    location: internal/hubissues/hubissues_test.go#trustServer
    summary: "The diff adds hand-written GitHub answers, a new trustServer type and /user plus author logins in boardcli's fakeInbox, where PATTERN-test-stand-ins requires recorded answers in one GitHub stand-in; the only recording kit, internal/testkit/ghrec, records pull-request scenarios only"
    fix: "Two choices for the parent. (a) Build what is missing: extend internal/testkit/ghrec with recordings of the issue read scenarios this diff drives (GET /user, an issue and its comments with trusted, outsider and unnamed authors, a failed login read), each recorded through a tier3 contract test against a real repository, and move TestReadIssue_JudgesEveryAuthorAgainstTheTokenLogin, TestReadOpenIssues_JudgesEachIssueApart and the boardcli strand tests onto replays of them. (b) Accept the gap: record that this task extends the standing hand-written GitHub servers the inventory (docs/research/no-fake-other-modules/mail-board.md, the hubissues and boardcli rows) already lists for a later sweep."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/boardengine/intakeguard_test.go#TestIntakeStrandGuard
    summary: "The TypeLabelAdd row adds a type label to the task existing, which the no-note branch refuses anyway, so no test fails if the type-label check on a note, the change that would steer a note into triage, breaks"
    fix: "In TestIntakeStrandGuard, change the TypeLabelAdd row's act to upsert(map[string]any{\"slug\": \"idea\", \"labels\": []string{\"bug\", \"enhancement\"}}), keeping wayForward `\"kind\":\"note\"`. idea is seeded as a note with labels [bug] in newGuardedBoard."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/boardengine/replay_test.go#TestFabricReplay
    summary: "No test drives addEntry's new branch, which skips the outsider_text add clash and carries the mark onto origin's entry; a break there drops the mark on outsider text silently"
    fix: "Add one TestFabricReplay row in which neither base nor parent holds entry a, origin holds replayEntry(\"a\", withTitle(\"A\")) and the commit holds replayEntry(\"a\", withTitle(\"A\"), asOutsider). Its check asserts got[\"a\"].OutsiderText is true, and the row expects no lost change for outsider_text, in whatever way the table's existing add-clash rows assert their losses."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/beam/beam-template-intake.md:66
    summary: "The stencil drops the fork rule that it starts nothing: the old rule said it merges, promotes, starts or re-scopes nothing, and the new What you never do list leaves out starting, which no board guard covers"
    fix: "In the What you never do section, change the second bullet to read: Promote, release, merge, remove or re-scope an entry, start a run, or add a type label to an entry."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/intakeguard.go#judgeIntakeAdd
    summary: "A new note from the intake strand passes with project, front, lane, order, recipe, priority or discussed set, so the strand can place a note in a beam or its order, which D5 does not list among the passing changes"
    fix: "In judgeIntakeAdd, beside the status, run_settings and depends_on refusal, also refuse a new note whose Project, Lane, Order, Recipe, Priority, Front or Discussed field holds a value other than its zero value, with the same message shape and intakeOutcomes as the way forward."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/boardcli/intakestrand_test.go#TestIntakeList_FromTheStrandShowsOnlyItsListingOnceVerdictsAreRecorded
    summary: "No test covers a strand import whose verdict write fails; D5 says such a read writes nothing, and a break lands text on the board whose verdict the record lacks"
    fix: "In the UnwritableRecord subtest, also run intakeImport(&out, b, inbox.repo, `{\"issue\":2,\"slug\":\"theirs\"}`, caller) on a board from newStrandBoard(t, caller), and assert a non-zero exit and that board.json reads the same before and after. Unverified: that newStrandBoard's listing reader still reads the record once its directory is 0o555; it reads, and does not write, the record."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/intakeagent/agent_test.go#TestStart_LaunchesTheAgentAndRecordsIt
    summary: "The prompt check asserts four fragments of the stencil's static prose, which the test-economy rule forbids"
    fix: "In TestStart_LaunchesTheAgentAndRecordsIt, drop the fragments `\"into\"`, `\"completed\":true`, imported as a new note instead, and Its last line is `done`. from the fragment list, and keep the three that come from filled markers: the issue list, wantReport and ly:orch."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/githubclient/doc.go:6
    summary: "The package doc still says the package exposes no per-operation wrapper methods, only auth and client construction, and the next lines add Login, a per-operation read"
    fix: "In internal/githubclient/doc.go's Scope section, change the first sentence to: The package exposes auth, client construction and one read, Login. Then drop the added sentence's opening words The one read it makes is Login, so it reads: Login returns the login of the account the token belongs to, the auth's own identity, which a consumer judges authors against."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: plugins/ly/skills/board/SKILL.md:234
    summary: "The ly:board skill's Intake section, which the intake agent and the orch both load, has the reader take each issue onto the board, and names neither lym board intake start nor the strand's bounds"
    fix: "In the Intake section of plugins/ly/skills/board/SKILL.md, after Run intake only when the operator asks for it., say that the orch runs `lym board intake start`, which starts the intake agent, and that only that agent runs list --full, import and close. Add a bullet under import: from the intake agent's strand, list, import and close take only the strand's issues, a fold goes only into a note, and a note split from a comment names its issue in `\"issues\"`."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:484
    summary: "orch-role.md still forbids starting an intake fork, while intake is now an agent started with lym board intake start"
    fix: "In contracts/orchrole/orch-role.md:484, change the line to: never run `lym board intake start` on your own, at a wake, a landing or any other time."
---

### [BLOCKING] lym retro bypasses the intake strand's board guard

**Location:** `internal/retrocli/cli.go:245`

**Issue:** `openBoard` sets `cfg.StrandName` from the environment "so the board's guard judges a new task as it does on `lym board`", but only `boardcli`'s `PersistentPreRunE` sets `Config.IntakeListing`.
From the intake strand, `lym retro` runs `UpsertTask` and then `SetStatus(plan.Slug, nil)` (`internal/retrocli/cli.go:163,167`).
That files and releases a task.
`checkTaskCreation` passes, because `ly:intake` carries no slug, and `checkIntakeStrand` returns at once, because its reader is nil.
D5's rationale names this hole: "the run-agent check would let it create or release a task."

### [BLOCKING] New shuttle stand-ins above shuttleengine

**Location:** `internal/intakeagent/agent_test.go` (`shuttleFake`), `internal/boardcli/intakestrand_test.go` (`recordShuttle`)

**Issue:** Both tests fake the `intakeagent.Shuttle` interface, which boardcli fills in production from `shuttleengine.Runner` and reed.
PATTERN-test-stand-ins says a fake of an interface the module declares simulates the module that fills it in production.
A stand-in for the outside thing sits below the one module that reaches it, so every module above stays real, and no change adds a stand-in this rule forbids.
The inventory rules the same pattern in dobbyengine (`tidyShuttleFake`, `docs/research/no-fake-other-modules/mail-board.md:121`) as `real`: a real shuttle over the LLM session stand-in.
`internal/testkit/shuttlefake` provides that stand-in, and `internal/websterengine/runlevel_test.go:328` shows a runner built over it.

### [BLOCKING] New hand-written GitHub answers

**Location:** `internal/hubissues/hubissues_test.go` (`trustServer`), `internal/boardcli/intake_test.go` (`fakeInbox`'s `/user` and `user` fields)

**Issue:** PATTERN-test-stand-ins requires a GitHub stand-in to answer only what was recorded from GitHub, in one stand-in per boundary.
The diff writes new answers by hand: the token login, issue authors and comment authors.
The inventory lists both servers for replacement by one recorded GitHub kit (`mail-board.md:139,170`).
`internal/testkit/ghrec` is that kind of kit, but it holds pull-request scenarios only, so moving these tests onto recordings means recording new scenarios against real GitHub.
That is the parent's call, raised as a `decision`.

### [MEDIUM] The type-label refusal on a note is untested

**Location:** `internal/boardengine/intakeguard_test.go:444`

**Issue:** `existing` is seeded as a task, so `judgeIntakeChange`'s no-note branch would refuse this row even without the type-label check.
The guarded case, a strand steering an existing note into triage by labelling it `bug`, has no failing test.

### [MEDIUM] addEntry's outsider-mark carry is untested

**Location:** `internal/boardengine/replay.go` (`addEntry`)

**Issue:** The new row in `TestFabricReplay` holds the entry in base and parent, so it drives the field-change path.
The add-clash branch, which skips the `outsider_text` clash and sets the mark on origin's entry, runs in no test.

### [MEDIUM] The stencil drops "starts nothing"

**Location:** `contracts/stencils/beam/beam-template-intake.md:66`

**Issue:** The fork's rule read "merges, promotes, starts or re-scopes nothing".
D2 carries the rules over with the same conditions, and the new list leaves out starting.
The board guard does not bound a run start, so the prompt is the only bound.

### [LOW] A new note from the strand may carry beam placement fields

**Location:** `internal/boardengine/intakeguard.go` (`judgeIntakeAdd`)

**Issue:** Only status, run_settings and depends_on are refused on a new note.
A note naming a listed issue can still set `project`, `lane`, `order`, `front`, `recipe`, `priority` or `discussed`.

### [LOW] A strand import whose verdict write fails is untested

**Location:** `internal/boardcli/intakestrand_test.go`

**Issue:** The unwritable-record case drives only `intakeList`.
The import path's refusal, which D5 requires to write nothing, has no test.

### [LOW] Static-prose assertions on the intake stencil

**Location:** `internal/intakeagent/agent_test.go:373`

**Issue:** Four of the fragments are fixed stencil text, not filled markers.

### [LOW] githubclient's doc contradicts itself

**Location:** `internal/githubclient/doc.go:6`

**Issue:** "No per-operation wrapper methods" stands next to the new `Login` read.

### [LOW] The ly:board skill's Intake section is stale

**Location:** `plugins/ly/skills/board/SKILL.md:234`

**Issue:** The section still has whoever loads the skill take each issue onto the board.
It does not name `start`, the strand's listing bounds, or the `"issues"` a split note now needs.

### [LOW] orch-role.md still names an intake fork

**Location:** `contracts/orchrole/orch-role.md:484`

**Issue:** The line forbids starting "an intake fork", and the diff replaced the fork with an agent the orch starts through `lym board intake start`.

## Rejected

- code-scope's `intake start` skipping open issues an entry records: every intake verb uses "open issue" for the open issues no entry records (`intake list`'s help), and an agent given a recorded issue would only get `recorded` back from its import.
- code-correctness's retry wording on a failed `ReadIssue`: D5 asks that a trust read that fails refuse the write naming a retry, and the code does that.
- code-correctness's `Conclude` losing the report path on a read error: `Conclude` returns the `Conclusion` holding the taken `Record`, `ReportPath` included, together with the error, so a caller keeps the path.

---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/boardengine/triageguard.go#judgeTriageCreate
    summary: A create write passes when the listed note already carries depends_on, so the guard lets through a triage task with depends_on, against D5's Bound that every such task is draft and has no depends_on
    fix: "In `judgeTriageCreate` (internal/boardengine/triageguard.go), right after the `task.OutsiderText` check, add `if len(task.DependsOn) > 0 { return b.triageWaitsRefusal(task.Slug, \"carries depends_on\") }`, so a note whose task would carry depends_on is left out of the bundle and reported `waits`. A removed note's depends_on is not carried by `MergeTasks`, so only the created task needs the check. In `internal/boardengine/triageguard_test.go`, seed one more listed note in `newTriageBoard` with `\"depends_on\": []string{\"waiting\"}` (for example slug `dependent`), add it to the `listed` record's Listing and to the helper's doc comment, and add a refused row to `TestTriageStrandGuard` that upserts `darn(\"dependent\", nil)` and expects \"report it `waits`\". Unverified: that the store accepts a note whose depends_on names the task `waiting`; only projects are barred from depends_on (task.go:442-452). In `_lym/landing/summary.md` under Design decisions, replace \"A note's own `depends_on` carries onto its task unchanged; the guard refuses a write that changes it.\" with a line saying that a note carrying depends_on is refused as a create write and reported `waits`, and that a write changing depends_on is refused."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: internal/retrocli/cli.go#openBoard
    summary: The retro verb's board opener wires the intake listing but no TriageListing, so a triage-role session's write through it skips the triage guard, and the prime's slug-free triage strand can file and release a task there
    fix: "In `openBoard` (internal/retrocli/cli.go), after the `intakeagent.IsStrand` branch, parse `cfg.StrandName` with `agentname.Parse`. When it parses and `agentname.MatchesRole(name.Role, agentname.RoleTriage)` holds, resolve `recordPath, err := hubgeom.TriageRecordPath(location, name.Slug)`, return the error if it fails, and set `cfg.TriageListing = func() (boardengine.TriageRecord, bool, error) { return boardengine.ReadTriageRecord(recordPath) }`. The file already imports agentname, hubgeom and boardengine. Extend the doc comment of `openBoard` to say that a triage agent's strand carries its record too, so the board bounds its writes as it does on `lym board`."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardcli/runsettings.go#refuseRunSettingsCaller
    summary: The doc comment of refuseRunSettingsCaller still says every other session whose name carries a slug is refused, but the diff passes every triage-role session
    fix: "In the doc comment of `refuseRunSettingsCaller` (internal/boardcli/runsettings.go), before the line \"Every other session whose strand name carries a slug is refused.\", add: \"A session of the triage agent's role may too, since the board's triage guard judges its profile and refuses a run_settings or account change.\""
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-lym-files.md:24
    summary: PATTERN-lym-files lists the run-related caches under .lym and names the intake agent's beam/intake.json, but not the triage record beam/triage.json the diff names
    fix: "In pattern/PATTERN-lym-files.md, in the bullet that lists the run-related caches under `.lym`, change the line \"the intake agent's `beam/intake.json` and its reports,\" to \"the intake agent's `beam/intake.json` and its reports, the triage agent's `beam/triage.json`,\"."
---

## Review

The answer key is the decision record alone: the board entry under `## Goal`, amended by the record's added entries.
The parent's two standing entries, which keep the triage agent's tasks draft and refuse a removed note that carries `outsider_text`, hold the measure.
The arbiter's one-write release is withdrawn.

The guard follows the intake guard's shape.
It runs in the write path after `applyDraftRule` and `stampReleases`, under the write lock (`board.go:182-196`), and judges the net change from `loaded`.
It sits in its own file, `triageguard.go` (238 lines), and leaves `store.go` untouched.
`checkDiscussedPromotion` still runs after it with no exemption for the strand.
`checkTaskCreation` passes only the strand the record names, and a triage-role name with no reader stays refused.
The pure `mergedOrder` runs the old loop unchanged, and `TestMergeTasks` still pins the merge's order rewrite.
The exports match the Goal: `agentname.RoleTriage`, `lymdirs.TriageRecordName`, `hubgeom.TriageRecordPath` with the prime's directory for an empty slug, and `boardengine.TriageRecord` with keys `strand` and `listing`, read by `ReadTriageRecord`.
The `runsettings.go` change is forced: without it, the CLI refuses the profile that D5's create write must set.
The board guard still refuses a `run_settings` or `account` change in either write.

### [MEDIUM] A listed note's own depends_on passes onto the created task

**Location:** `internal/boardengine/triageguard.go#judgeTriageCreate`

**Issue:** `changedFields` reports only the fields a write changes.
A note can carry `depends_on`, since only a project is barred from it (`task.go:442-452`).
When such a note becomes a task, the field never shows as changed and the create write passes.
D5's Bound says the guard lets through only darn tasks "each draft and with no `depends_on`", and the parent's entry leaves depends_on to the orch.
The change description states the carry-over as a design choice ("A note's own `depends_on` carries onto its task unchanged"), which contradicts the Bound.

### [MEDIUM] The retro verb's board skips the triage guard

**Location:** `internal/retrocli/cli.go#openBoard`

**Issue:** `openBoard` sets `IntakeListing` for an intake strand (`retrocli/cli.go:256-262`) but never sets `TriageListing`.
The retro verb then upserts a task and releases it (`retrocli/cli.go:162-170`).
For a beam's triage strand, `checkTaskCreation` still refuses the new task.
The prime's triage strand has no slug, so it is no run agent, and its retro write passes unjudged.
The Goal's Delivers asks that "a board opened by a session of the `triage` role reads the triage record", and the intake precedent wires both openers.

### [LOW] The run-settings caller check's doc comment is stale

**Location:** `internal/boardcli/runsettings.go#refuseRunSettingsCaller`

**Issue:** The comment ends "Every other session whose strand name carries a slug is refused."
The new early return at `runsettings.go:179-182` passes a triage-role session, so the contract the comment states no longer holds.

### [LOW] PATTERN-lym-files omits the triage record

**Location:** `pattern/PATTERN-lym-files.md:24`

**Issue:** The entry lists every run-related cache under `.lym`, the intake agent's `beam/intake.json` among them.
The record's Constraints name `PATTERN-lym-files` for the triage record, which the diff adds as `lymdirs.TriageRecordName`, and the list does not name it.

## Rejected

- code-tests' missing row for a `run_settings` or `account` change: such a change takes the same `default` branch of `judgeTriageCreate` that the `DependsOnSet` and `ClearedProject` rows already reach and pin.
- code-tests' redundant `TestTaskCreationGuard` row: it is a row in an existing table, not a new test. It pins a behaviour no other row holds: a triage-role name gets no exemption from its role alone, only from a record that names it.
- code-correctness' unreachable `location == nil` branch in `boardcli/cli.go`: the branch guards a nil dereference in a closure handed to another package. That code is unreachable only because of the write path's ordering in `boardengine`, an invariant across two packages, and the guard costs nothing.

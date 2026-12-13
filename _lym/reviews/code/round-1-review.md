---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/piecer.go#parsePiecerVerdict
    summary: "The line-by-line fallback keeps YAML syntax in a value as literal text, so a quoted or commented verdict or verb (verb: \"respawn\", verdict: settled # done) beside an unquoted colon in why is refused and handed on to the orch, the fall-through the record rules out."
    fix: "In parsePiecerVerdict's fallback loop, when a line opens with a known key, decode its value before storing it: run yaml.Unmarshal([]byte(strings.TrimSpace(value)), &decoded) into a local string decoded, and store decoded when that succeeds, else the trimmed raw value as now. This strips matching quotes and a trailing comment, and turns a lone block-scalar indicator (|, >, |-, >-) into an empty value that the continuation lines then fill; a value holding a colon and a space fails to decode and keeps its raw text. Add a row to TestPiecer_RunNotice in internal/dobbyengine/piecer_test.go beside AVerdictWhoseUnquotedWhyHoldsAColonIsRead, with verdict \"verdict: settled\\nverb: \\\"respawn\\\"\\nwhy: the driver strand had died: lym loom start brought it back\\n\", started 1 and events [\"settle/piecer/lym-settle/batched\"]. Unverified: that yaml.v3 decodes a bare | into an empty string rather than an error; if it errors, store the empty string for a value matching ^[|>][-+]?$ explicitly."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/piecer.go#parsePiecerVerdict
    summary: In the fallback a later line opening with a key already set, such as a wrapped why line beginning verb colon, replaces that field, so free text can overwrite the verb or verdict instead of continuing the field above.
    fix: "In parsePiecerVerdict's fallback loop, track which keys were already set (a map[string]bool or a set of the field pointers); a line whose key was already set continues the current field like any other non-blank line instead of resetting it. Keep the first occurrence of each key as the value."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battenshed/innerrun_spawnconfirm.go#spawnWaits
    summary: "Once a long park spends the respawn cap, later passes skip the spawn and runningStep overwrites the reason file with the generic running text, so the claim that the batten run's status names the park holds only for the first respawnCap passes."
    fix: "In the spawnWaits doc comment, replace \"its wait reason goes to the reason file, so the batten run's status names the park\" with \"its wait reason goes to the reason file on each refused spawn; once the respawn cap is spent the row spawns no more and reports the generic running wait\". In internal/battenshed/doc.go, extend the sentence \"The refused spawns count toward the respawn cap, so a long park spawns no more than the cap allows.\" with \", after which the row's wait reason no longer names the park\"."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battenshed/innerrun.go:361
    summary: "The Call doc comment still says an error from deps.Spawn other than ErrChildDriverStarting is a hard error, and names only ErrChildDriverStarting as the refusal that yields counted as a respawn; ErrChildParked now yields the same way."
    fix: "In the Call doc comment in internal/battenshed/innerrun.go, change \"An error from deps.Spawn other than ErrChildDriverStarting is a hard error, not Stuck:\" to \"An error from deps.Spawn other than ErrChildDriverStarting or ErrChildParked is a hard error, not Stuck:\", and after the ErrChildDriverStarting sentences (around line 335) add \"A spawn refused with ErrChildParked found the run parked at a dependency wait row: it writes no marker, reports the park as the wait reason and yields, counted as a respawn.\""
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battenshed/deps.go:185
    summary: The Spawn field doc lists each refusal sentinel a bootstrap can return but not the parked refusal wrapping ErrChildParked.
    fix: "After \"That refusal returns an error wrapping ErrChildDriverStarting.\" in the Spawn field doc of internal/battenshed/deps.go, add \"A bootstrap refused because the run is parked at a dependency wait row returns an error wrapping ErrChildParked.\""
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/start.go:623
    summary: "The lym loom start and lym loom resume help texts name each refusal kind they write but not the new kind parked."
    fix: "In the Long help of the start command in internal/loomcli/start.go, before \"A run the act rule waits on, such as a cancelling or cancelled one, is refused with its way forward.\", add \"A run parked at a dependency wait row is refused with the kind \\\"parked\\\"; its parent worktree's dobby resumes it once its dependencies land.\" Add the same sentence at the same place in the resume command's Long help in internal/loomcli/resume.go (around line 327)."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1557
    summary: The overview's loom section lists each start and resume refusal kind and how batten's Inner-Run treats it, but not the new retryable kind parked.
    fix: "In docs/overview.md after the paragraph naming the kind paused (around line 1557), add \"`start` and `resume` refuse a run parked at a dependency wait row with the retryable kind `parked`. Batten's Inner-Run yields on it, and the dobby resumes the run once its dependencies land.\""
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:62
    summary: "The blast radius batten names less than the diff can break: the diff also changes how the dobby reads every piecer verdict and the refusal envelope of lym loom start and resume."
    fix: "In _lym/landing/summary.md's Merge danger section, change the line to \"**Blast radius:** runs\"."
---

The diff builds both fixes the board entry asks for.
Batten's Run-Shed now yields on a child parked at a dependency wait row instead of failing,
and the piecer's verdict reader no longer drops a verdict whose free text breaks YAML.
No finding blocks.

### [MEDIUM] The fallback reader keeps quotes and comments, so a quoted verb still falls through

**Location:** `internal/dobbyengine/piecer.go#parsePiecerVerdict`
**Issue:** The fallback runs only when the strict parse fails, and it stores the raw text after the colon.
Take a file with `verb: "respawn"` and an unquoted why holding `: `.
The strict parse fails on the why, and the fallback sets the verb to `"respawn"` with its quotes.
`readPiecerVerdict` refuses that verb, and `settlePiecer` hands the stop on to the orch at the deadline.
A trailing `# comment` after the verdict or verb has the same effect.
Both are format slips, and the record says such a slip never falls through to the orch.

### [LOW] A wrapped line opening with a key word overwrites that field

**Location:** `internal/dobbyengine/piecer.go#parsePiecerVerdict`
**Issue:** In the fallback, a later line that opens with `verdict:`, `verb:`, `why:` or `question:` resets that field.
A why that wraps onto a line beginning `verb: ...` replaces the verb the piecer recorded.
This is a wrong value, not a refusal.

### [LOW] Past the respawn cap the wait reason stops naming the park

**Location:** `internal/battenshed/innerrun_spawnconfirm.go#spawnWaits`
**Issue:** Each refused spawn is counted (`innerrun.go:531-536`).
After `respawnCap` passes the Call skips the spawn (`innerrun.go:488`) and reaches `runningStep`, which writes the generic running reason (`innerrun.go:896`).
The dobby neither notices nor chases the capped park, since `runNotices` and the knock-off pass skip parked runs (`runnotice.go:215`, `knockoff.go:315`).
The resume pass resets the count (`innerrun.go:439-441`), so a real driver death after the dependencies land gets the full budget.
Only the doc claim is wrong.

### [LOW] InnerRun's Call doc names only ErrChildDriverStarting as a yielding refusal

**Location:** `internal/battenshed/innerrun.go:361`
**Issue:** The Call doc still says every other Spawn error is a hard error.

### [LOW] The Spawn field doc omits the parked refusal

**Location:** `internal/battenshed/deps.go:185`
**Issue:** It lists the not-parked, driver-busy and driver-starting refusals, but not the parked one.

### [LOW] Start and resume help omit the parked kind

**Location:** `internal/loomcli/start.go:623`
**Issue:** Both help texts name every other refusal kind they write.
`internal/loomcli/doc.go` was updated, but these help texts were not.

### [LOW] The overview omits the parked kind

**Location:** `docs/overview.md:1557`
**Issue:** The overview lists each start and resume refusal kind and how Inner-Run treats it, but not `parked`.

### [LOW] The blast radius is too narrow

**Location:** `_lym/landing/summary.md:62`
**Issue:** If the change is wrong, the dobby's piecer settlement and loom's start and resume refusals can break as well as batten.
The `two-way` door holds: the new envelope kind is CLI output, and a binary that does not know it reads it as a refusal with no kind, which is what it read before.

## Rejected

- code-scope's D2 route finding: the record lists quoting and naming the failed field as two options for a stated aim, that a verdict never falls through on a format slip. A reader that recovers the values meets that aim directly. The remaining fall-throughs are F1 and F2.
- code-correctness's `#` truncation finding: strict YAML cutting a why at ` #` predates the diff, and the diff does not change it. The text is shortened rather than the verdict handed on, so the board entry does not cover it.
- code-correctness's cased or indented key case: the verdict is refused with an error naming the field, which the record allows. It is folded into F2's area, and no separate fix is warranted.

## Focus notes

- Long park: settled under F3. The orch sees no halt and the dobby does not chase the run. The respawn budget is reset by the resume pass. The commit message and the `doc.go` paragraph are accurate except for the wait-reason claim.
- Dobby side: a yielding pass ends with `ExitYield` and an envelope of outcome yielded (`battencli/drive.go:166`). The dobby records it as a pass that exited cleanly. Run notices, stall chases and piecer starts skip parked runs, so no path raises or chases the park.
- Parked-kind coverage: every start and resume route reaches `refuseByAct` through `refuseRestart`: `start.go:552`, `start.go:642`, `resume.go:358`, `brokerrun.go:228` and `brokerrun.go:276`. Batten spawns the child only through `childSpawnError`, and the tented start runs `refuseRestart` before it leaves the tent. `refuseUndrivenResume` refuses only a `--resume-parked` start, never a plain park, so it rightly emits no `parked` kind. The comments on `refuseByAct`, `ErrChildParked` and `StartParkedKind` match these routes.
- Lenient reader and format slips: settled under F1 and F2. When no line opens with a key, the bare YAML error still reaches the orch. That file has no field to name.
- Tests: each new row fails without the change. The piecer row pins settlement, not the why text. The InnerRun row pins the yield and the unrecorded spawn, not the reason file. Neither gap meets the rubric's bar for a test finding. F1's fix adds the row its own behaviour needs.

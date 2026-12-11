---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/reflect.go#prepareReflection
    summary: "A legal loom.friction.timeout_min of 0 (meaning defer to shuttle.run_timeout_min) gives the record a deadline of now and a backoff of 0, so the starter starts an agent, kills it on the next tick as timed out, and starts another on the tick after, forever."
    fix: "Give the step an effective timeout of at least one minute. In internal/beamcli/dobbyagents.go, dobbyFrictionReflectDeps' Config seam, when cfg.Friction.TimeoutMin is 0, load the shuttle config with shuttleengine.LoadConfig(dirs, shuttleengine.ConfigSpec().Name) (the call internal/beamcli/dobbyprime.go:46 already makes) and pass its RunTimeoutMin as TimeoutMin. In internal/dobbyengine/reflect.go, prepareReflection returns nil, nil (starts nothing) when cfg.TimeoutMin < 1, since shuttle.run_timeout_min 0 means a deadline equal to the start (internal/shuttleengine/config.go:54), and reflectionBackoff's caller in failReflection uses max(timeout, time.Minute) so a zero timeout never yields a zero wait. Document the 0 case on FrictionReflectConfig.TimeoutMin. Add a row to TestFrictionReflectStep in internal/dobbyengine/reflect_test.go with h.cfg.TimeoutMin = 0 asserting no agent starts. Unverified: whether a dobby worktree's dirs reach the hub's shuttle layer the same way the prime's do in dobbyprime.go."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/frictionengine/spec_test.go#TestReflectionPromptAndSpec
    summary: "The rewrite of the base test TestBuildReflectionSpec_SkillsAndParentDirective drops its assertions that the spec carries no inline Skills and no Requires and that the no-parent prompt lacks \"Your parent is\", with no Loosened-Check trailer and no other test holding them."
    fix: "In TestReflectionPromptAndSpec, add to the ReflectionSpec checks `len(spec.Skills) != 0 || len(spec.Requires) != 0` as an error, and after the prompt checks add `if tt.parent == \"\" && strings.Contains(prompt, \"Your parent is\")` as an error naming the no-parent variant. Unverified: that each restored assertion fails once ReflectionSpec sets Skills or Requires or the no-parent directive names a parent."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/reflect.go#failReflection
    summary: "failReflection reads the config before it stops the strand and clears the record, so a loom config that does not load blocks the deadline settle; and it clears the record before counting the failure, so a failed retry write leaves the attempt uncounted and the next tick starts again with no backoff."
    fix: "In failReflection, first update the retry state, then stop the strand, then clear the record. Read the config only for the backoff wait: when Config() fails, log it and use reflectionBackoffCap as the wait (or the last wait doubled), so the settle never depends on the config loading. Keep the log line naming the attempt and the next start."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/reflect.go#readReflection
    summary: "A covered-notes record or retry state that does not decode fails the step on every tick and nothing clears it, so the machine's reflection stops for good; readKeptAgents in loop.go reads an undecodable record as absent with one Warn."
    fix: "In readReflection, and at the retry-state read in prepareReflection, treat errors.Is(err, state.ErrDecode) as an absent record: log one logger.Warn naming the path and return the zero value with a nil error, as readKeptAgents in internal/dobbyengine/loop.go does. The next record or retry write then replaces the file."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/tidy.go:38
    summary: "The AgentShuttle doc still lists its users as the board-tidy and describer agents, though the friction reflection agent now runs through it too."
    fix: "Reword the AgentShuttle doc comment to name the group: \"AgentShuttle is the part of shuttle the agents dobby spawns run through.\" with no list of agents."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/loop.go:201
    summary: "The Deps.NearestOrch doc says it names the tidy agent's parent directive, though prepareReflection now reads it for the reflection agent's parent directive too."
    fix: "Reword the NearestOrch doc comment to \"NearestOrch returns the name of the nearest live orch that the parent directive of the agents dobby spawns names; empty means none.\""
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymdirs/doc.go:29
    summary: "The new doc line describes the covered-notes record and the retry state without naming HubFrictionRecordName and HubFrictionRetryName, while every other line of that doc opens with the constant it describes."
    fix: "Replace the line with \"HubFrictionRecordName and HubFrictionRetryName name the covered-notes record and the retry state of the dobby's reflection, beside HubFrictionRunsDirName.\""
---

### [BLOCKING] A zero friction timeout starts and kills a reflection agent on every other tick

**Location:** `internal/dobbyengine/reflect.go#prepareReflection`, with `failReflection` and `reflectionBackoff`
**Issue:** `internal/loomengine/config.go:899-917` accepts `loom.friction.timeout_min: 0`, meaning "defer to `shuttle.run_timeout_min`".
`prepareReflection` uses the value raw: `Deadline: now.Add(0)` and a spec `Timeout` of 0, which shuttle replaces with its run timeout, so the agent keeps running.
On the next tick no report exists and `now.Before(deadline)` is false, so `failReflection` stops the strand and counts a failure.
`reflectionBackoff(0, n)` returns 0 for every n, because the doubling of 0 stays 0, so `NextStart` is now and the tick after starts a fresh agent.
The loop never backs off and never lets an agent finish, so each pass is a billed launch that files nothing.
The default of 30 is unaffected; a hub that sets 0 gets the loop.

### [MEDIUM] The spec test rewrite drops three assertions without a Loosened-Check trailer

**Location:** `internal/frictionengine/spec_test.go#TestReflectionPromptAndSpec`
**Issue:** The base test asserted `len(spec.Skills) == 0`, `len(spec.Requires) == 0` and, for the no-parent row, that the prompt lacks "Your parent is".
The rewrite keeps the role, segment, outputs, interactive and fork checks but drops these three.
`shuttleparity`'s `buildReflection` builds its own spec through `promptSpec`, so it holds none of them on `ReflectionSpec`'s output, and neither commit of the range carries a `Loosened-Check:` trailer.

### [LOW] failReflection's order lets a config error block the settle and a failed write skip the backoff

**Location:** `internal/dobbyengine/reflect.go#failReflection`
**Issue:** `Config()` runs first, and its error returns before the strand stop and the record clear.
D4 has the starter settle the reflection whatever its model setting reads, but a loom config that does not load stops it from settling.
Then `clearReflection` runs before the retry `UpdateJSON`.
When that write fails, the record is already clear, the failure goes uncounted and the next tick starts a new attempt at once.

### [LOW] An undecodable reflection record halts the machine's reflection

**Location:** `internal/dobbyengine/reflect.go#readReflection`
**Issue:** `state.ReadJSON` returns `state.ErrDecode` for a malformed `reflection.json` or `retry.json`, and the step returns it on every tick.
No path clears the file, so no reflection runs on the machine until someone deletes it by hand.
The dobby's own state record, read by `readKeptAgents` in `loop.go`, reads as absent in that case.

### [LOW] The AgentShuttle doc lists its users without the reflection agent

**Location:** `internal/dobbyengine/tidy.go:38`
**Issue:** The comment ends "the board-tidy agent and the describer agent", but `FrictionReflectDeps.Shuttle` is an `AgentShuttle` too, which beamcli wires with `runnerAgentShuttle`.
The list of users is now wrong, and listing every consumer means the next agent will leave it wrong again.

### [LOW] The Deps.NearestOrch doc names only the tidy agent

**Location:** `internal/dobbyengine/loop.go:201`
**Issue:** `prepareReflection` calls `d.deps.NearestOrch()` for the reflection agent's parent directive.
The diff updated the `StencilsDir` doc beside it to "the agents' stencils" but left this one naming the tidy agent alone.

### [NIT] lymdirs' package doc does not name the two new record constants

**Location:** `internal/lymdirs/doc.go:29`
**Issue:** Every line of that list in the package doc opens with the constant it describes, including `FrictionReflectDirName` on the next line.
The new line describes the record and the retry state without naming `HubFrictionRecordName` or `HubFrictionRetryName`.

## Rejected

- code-correctness item 2, the failed agent start leaves the record with no strand until its deadline: the fork itself listed it as checked and not a defect. The change description states it as a design decision, and D4's no-strand settle covers it.
- code-scope: no findings. Every hunk traces to a goal point of the entry or is forced by one, and every goal point has a hunk that builds it.

Holistic notes, for the record: the lock discipline matches D4. The lock is taken with `TryAcquireWriteLock` and held over the record and retry reads and writes, the note copy and delete, and the strand stop, and it is released before `Start`.
The GUID update after the start runs outside the lock, which is the order D4 gives, and the `AttemptDir` check guards it.
A dobby that is not the starter leaves the record alone while the starter's `.git` exists and clears it, keeping every note, once that `.git` is gone or the deadline is 24 hours past.
The acceptance criterion's cases each have a subtest in `TestFrictionReflectStep`.
The stencil, `PATTERN-run-records`, `PATTERN-lym-files` and overview wording carry what D5 and the Constraints ask for.
The change description's one-way door and `dobby` blast radius agree with the diff.

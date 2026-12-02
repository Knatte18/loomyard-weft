---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/doc.go:57
    summary: The new lane paragraph in boardengine's doc.go documents dobby behaviour, which PATTERN-code-conventions forbids (a package's doc.go documents only that package).
    fix: "In internal/boardengine/doc.go, delete the line \"// The dobby of the worktree that starts a fast-lane project's tasks keeps one run of the project going.\" from the lane paragraph. Keep the paragraph's board facts: the field, LaneFast as the one lane, who may carry it, the refusals, and that a lane is no scope change. internal/dobbyengine/doc.go already documents the dobby side."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/starts.go#startReady
    summary: A fast-lane task whose first-pass spawn fails is spawned a second time in the same tick at its own queue place. It takes two slots, and its backoff doubles at once.
    fix: "In startReady (internal/dobbyengine/starts.go), declare `tried := map[string]bool{}` before the candidates loop. Beside the `d.flights` check at the loop's top, add `if tried[task.Slug] { continue }`. Set `tried[task.Slug] = true` just before `d.startFirstPass(task, now)`. A prefix task that was skipped (run going, pause, backoff) is never marked, so it is still weighed at its queue place. Add a row to TestStartReady_FastLane where the lane task's spawn fails, and want exactly one spawn attempt. Unverified: whether passFake can fail a spawn; I did not read its spawn method in passes_test.go."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: plugins/ly/skills/board/SKILL.md:198
    summary: The board skill still says a parent's dobby starts released tasks in plain queue order (front task, then oldest release). Its project paragraph lists `order` and `beam` but not the new `lane` field.
    fix: "In plugins/ly/skills/board/SKILL.md, extend line 198 to say that a fast-lane project with no run going has its ready tasks start ahead of the rest of the queue, after an open front task and never past beam.max_runs. In the `project` bullet (lines 22-30), add a line that a project's `lane` field set to \"fast\" with a board write puts it in the fast lane, and \"\" clears it."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/dobbyengine/starts.go#noticeDryLanes
    summary: The dry notice also requires that the project has no run going. The entry asks for a notice once a fast-lane project has no startable released task left, so the orch learns only after the last run ends and loses the lead time to queue the next task.
    fix: "In noticeDryLanes (internal/dobbyengine/starts.go), count a project as dry on `!d.startableIn(tasks, project)` alone, dropping `!d.projectRunGoing(project, projectOf)`. Update the sentences that say dry needs no run going to match: the noticeDryLanes doc comment, the dry bullet in internal/dobbyengine/doc.go, and docs/overview.md line 904. Rework TestStartReady_DryFastLane's second phase: re-arm by releasing a new startable task of p1 for one tick, then holding it on a dependency, and want a second notice. Add a step where p1's only task has started (status running), and want a notice while that run is going."
---

The diff builds the lane field, the start order and the dry notice the entry asks for.
The heddle rule rewrite is scheduled for after landing and lives in the hub's records, so the diff is right not to carry it.
The start order keeps every cap: the lane tasks are a prefix of the one start loop, so `beam.max_runs`, the hub cap, the task-limit hold and pauses apply alike, and an open front task bypasses the prefix.

### [BLOCKING] boardengine's doc.go documents dobby behaviour

**Location:** `internal/boardengine/doc.go:57`

**Issue:** `PATTERN-code-conventions` says a package's `doc.go` documents only that package.
The new sentence "The dobby of the worktree that starts a fast-lane project's tasks keeps one run of the project going" describes `dobbyengine`'s behaviour.
`internal/dobbyengine/doc.go` already states it in its own fast-lane bullets.

### [MEDIUM] A failed fast-lane spawn is retried in the same tick

**Location:** `internal/dobbyengine/starts.go#startReady`

**Issue:** `fastLaneFirst` returns the ready lane tasks followed by the whole queue, so a lane task appears twice in `candidates`.
When `SpawnPass` fails, `startFirstPass` calls `refusedStart`, which writes the backoff to disk and adds no flight.
At the task's second place the `d.flights` check misses it, and `attempt` comes from the `current` snapshot read before the loop, so `NextTry` is still zero.
The spawn runs again: `running++` runs twice for one task, and the second `nextStartTry` doubles the interval right away.
Before the diff each task appeared once in `candidates`, so this could not happen.

### [MEDIUM] The board skill is left stale on queue order and project fields

**Location:** `plugins/ly/skills/board/SKILL.md:198`

**Issue:** Line 198 reads "A parent's dobby starts its released tasks in queue order: its front task first, then the oldest release first", which the fast lane now contradicts.
The `project` bullet (lines 22-30) names `order` and `beam` but not `lane`.
The skill is where an orch or agent learns board writes and queue order.
The entry's point is that the fast lane is a board setting set with a board write, not a rule the orch must remember.

### [MEDIUM] The dry notice waits for the project's last run to end

**Location:** `internal/dobbyengine/starts.go#noticeDryLanes`

**Issue:** The entry's Design says the dobby posts the notice "when a fast-lane project has no startable released task left".
The operator decision counts a project dry when its released tasks all wait on other entries.
Neither statement is conditioned on a run.
`noticeDryLanes` also requires `!d.projectRunGoing(...)`, so a project whose only task is running gets its notice only once that run ends.
The slot then frees in the same tick that the notice goes out, and the next queue task takes it before the orch can propose the project's next task.
The Seen paragraph's state, "one run going or a task first in the queue", is what an early notice keeps.

## Rejected

- code-tests: no test for the `lane` row of `replayFields`. A lost lane only changes start order: it lands no wrong code and loses no run data or record. A missing test for one key is no finding.
- code-scope, second point: released tasks held by ownership, a refusal, an adopt hold or a pause keep a project from reading as dry. The operator decision counts as dry only tasks that wait on other entries, and those holds post their own notices.
- code-affected-set, `boardengine/doc.go:278` left incomplete: the line predates the diff, and extending it would add more dobby behaviour to boardengine's doc, which F1 asks to keep out.

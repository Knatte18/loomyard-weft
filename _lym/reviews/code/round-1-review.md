---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedrecipe/entries_bouncer.go:124
    summary: The diff declares ApproveSeamKey for the approve_seam config key, but the Bouncer constructor's configRejectUnknown list in the same file still spells it as the literal "approve_seam", breaking PATTERN-code-conventions (declared once and referenced everywhere, never a repeated literal).
    fix: "In internal/shedrecipe/entries_bouncer.go:124, replace the literal \"approve_seam\" in the configRejectUnknown argument list with ApproveSeamKey (same package, declared at line 18). Leave the other keys in the list as they are."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/view.go:176
    summary: "An open front task that the plan-ahead check admits shows as ready in BuildView, which skips every cap for the front task, while startReady still holds it at the plan-ahead bound (starts.go:176), so the view and the start step read different conditions."
    fix: "Keep the start step as it is, since the entry allows no plan-ahead start while the counted runs number beam.max_runs, and make the view apply the bound to the front task too. In BuildView, after the existing `if !heldByEntry(...) && ... && !isFront && !waiting.ReadyHold { ... }` block, add `if isFront && !heldByEntry(task, covered) && waiting.NextTry.IsZero() && !waiting.ReadyHold { waiting.AtPlanAheadMax = startsAhead(task) && ahead >= in.Config.MaxRuns }`. Extend BuildView's doc comment: the open front task takes no slot under either cap but is still held by the plan-ahead bound. Extend startReady's doc line at starts.go:125 the same way. Add a row to TestStartReady_PlanAhead, with a released front task the check admits and two parkedAheadRun runs at maxRuns 2, that wants no first pass. Add the matching TestBuildView row, which wants the front task AtPlanAheadMax. The fixture is frontTask in starts_test.go. Unverified: whether openFront picks a front task that has pending dependencies when its Front and Project match; frontTask sets both."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbyreads.go:342
    summary: "No test pins that DobbyRuns sets RunView.AheadMarked from the run's board entry. Deleting the line leaves every test green, because starts_test.go sets AheadMarked by hand. The bound on a run that keeps its ahead_of mark after its dependency lands rests on this line alone."
    fix: "In internal/battencli, extend the existing test that drives DobbyRuns over a hub board (find it with grep `DobbyRuns(` in the package's _test.go files; which table to extend is unverified). Add a case whose run entry carries `\"ahead_of\":[\"z\"]` and has no dependency pending, and assert AheadMarked is true and DependencyPending false. Add a second case with no ahead_of that asserts AheadMarked is false."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/starts.go:429
    summary: "countsAhead counts a listed run that the state record marks OwnedElsewhere, although slotsTaken exempts such a run. A plan-ahead run another machine took over therefore keeps holding this dobby's plan-ahead starts and is counted by both machines. BuildView repeats this at view.go:154-159."
    fix: "Change countsAhead to take the run's record entry: `func countsAhead(run RunView, record State) bool { return !record.Runs[run.Slug].OwnedElsewhere && !run.EntryEnded && (run.AheadMarked || run.DependencyPending) }`. Change planAheadRuns to `planAheadRuns(current State)`, calling countsAhead(run, current), and have startReady pass its `current`. In BuildView, call countsAhead(run, in.Record). Update both doc comments to name the exemption. Add a TestStartReady_PlanAhead row in which one of two counted runs is recorded owned elsewhere, and assert the ahead task starts. Unverified: how passHarness seeds a run's OwnedElsewhere in the state record; it may need an UpdateState call before the tick."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbyreading_test.go#TestDobbyTasks_PlanAhead
    summary: "No test pins that a plan-ahead judgment which fails to read holds the start. Every hold row of TestDobbyTasks_PlanAhead would also pass if the judgment errored, so the table cannot tell a hold by verdict from a hold by failure."
    fix: "Add one case to TestDobbyTasks_PlanAhead, or a sibling subtest, whose judgment fails, and assert PlanAhead is false while PendingDependencies is still [a]. For the failure, give the dependency a recipe the embedded set lacks, such as `\"recipe\":\"nosuch\"`, so loomrecipe.Expanded refuses it. Unverified: whether boardengine.ReadTasks or RecipeOf accepts an unknown recipe name in the fixture board."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/view_test.go#TestBuildView
    summary: "Two BuildView behaviours are unpinned: a plan-ahead task earlier in the queue counting toward the bound (ahead++), and a bound-held task taking no slot. The existing bound row passes with either broken, since both of its runs carry NoSlot."
    fix: "Add two TestBuildView rows. In the first, one parkedAheadRun and tasks aheadTask(\"a1\"), aheadTask(\"a2\") at MaxRuns 2 want a1 ready and a2 AtPlanAheadMax. In the second, one runningRun that takes a slot and one marked so it counts ahead, at MaxRuns 2, with tasks aheadTask(\"ahead\") then readyTask(\"plain\"), want ahead AtPlanAheadMax and plain ready. That shows the held task left the one free slot to plain."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/dobbyreads.go:622
    summary: "The unreadablePlanAhead episode recovers only inside admits, which runs only while the task has a dependency pending. A failure that stands when the dependency lands, or when the task starts or leaves the board, is never recovered, so a later failure for the same slug logs no Warn."
    fix: "In DobbyTasks, where `if len(view.PendingDependencies) > 0 { view.PlanAhead = ahead.admits(...) }` sits, add an else branch for released tasks: `else { unreadablePlanAhead.Recover(task.Slug, \"battencli: whether a released task starts ahead of its dependencies reads again\", \"slug\", task.Slug) }`. That ends the episode once the judgment no longer applies. Unverified: whether logger.EpisodeSet.Recover on a slug with no open episode logs nothing; read its doc before relying on it."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/cli.go:343
    summary: "The `lym beam status` help still says a released task waits on its open dependencies. It names neither case the diff adds: a task ready to start ahead of its dependencies, and a task held while runs ahead of their dependencies fill beam.max_runs."
    fix: "In the Long text of the status command in internal/beamcli/cli.go (lines 339-345), change \"open dependencies\" to \"open dependencies, unless it may start ahead of them\". Add \"runs ahead of their dependencies at \" + maxRunsName() to the list of holds. After \"A ready task shows its last refused start when one is recorded.\", add \"A task starting ahead of its dependencies shows them on its ready line.\""
  - id: F9
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/view.go:185
    summary: "BuildView counts a plan-ahead task toward the bound even when that task is itself held at AtMaxRuns, AtHubMaxRuns or HubUnread, which the start step never counts. A later plan-ahead task can then show the plan-ahead bound as its reason instead of the cap that holds it."
    fix: "In BuildView, change `if startsAhead(task) { ahead++ }` to `if startsAhead(task) && !waiting.AtMaxRuns && !waiting.AtHubMaxRuns && !waiting.HubUnread { ahead++ }`."
  - id: F10
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/shedbuild/planahead_test.go#TestWritesDiscussion
    summary: "WritesDiscussion walks every segment of BlockPath for an undiscussed gate, but no row nests the discussion recipe in a block inside an undiscussed-gated block, so the outer-block case is unpinned."
    fix: "Add a TestWritesDiscussion row: an outer recipe whose block row runs a middle recipe under block_gate undiscussed, where the middle recipe runs the discussion recipe in a block gated always. With discussed true, want false. Register the middle recipe in the sources map that expandedFixture takes."
---

### [BLOCKING] approve_seam key kept as a literal beside its new constant

**Location:** internal/shedrecipe/entries_bouncer.go:124

**Issue:** The diff adds `ApproveSeamKey` and uses it in the constructor's `configString` call and its refusal, but `configRejectUnknown` in the same function still lists `"approve_seam"` as a literal.
PATTERN-code-conventions, background `## Named constants`: "one named constant, declared once and referenced everywhere, never a repeated literal".
The diff created the constant, so the second spelling of the name is its own.
A grep of production Go finds no other literal.

### [MEDIUM] Front task: the view says ready while the start step holds it at the plan-ahead bound

**Location:** internal/dobbyengine/view.go:176

**Issue:** `startReady` narrows the candidates to the open front task with `pastMaxRuns` set and then still applies `startsAhead(task) && aheadRuns >= cfg.MaxRuns` (starts.go:176).
`BuildView` excludes `isFront` from the whole cap block, so `AtPlanAheadMax` stays false and `Ready()` reports the task ready.
The decision record asks the view and the start step to read the plan-ahead start condition together.
The code-tests lens raised the same gap as a missing row; it is folded in here.

### [MEDIUM] RunView.AheadMarked has no test at its one writer

**Location:** internal/battencli/dobbyreads.go:342

**Issue:** A grep of `AheadMarked` over test files finds it only in starts_test.go, set by hand.
The bound's ahead_of half, which keeps a parked chain link counted after its dependency lands until its mark clears, is therefore unpinned at the reader that feeds it.

### [LOW] The plan-ahead bound counts runs owned by another machine

**Location:** internal/dobbyengine/starts.go:429

**Issue:** `slotsTaken` exempts `record.Runs[slug].OwnedElsewhere` (starts.go:401), and the record's Fact lists it among the exemptions.
`countsAhead` exempts only `EntryEnded`.
A plan-ahead run that another machine took over is driven and counted there, and still holds this dobby's plan-ahead starts.

### [LOW] An unreadable plan-ahead judgment's hold is untested

**Location:** internal/battencli/dobbyreading_test.go#TestDobbyTasks_PlanAhead

**Issue:** `admits` turns any read error into a hold with a Warn episode, and the change description states that behaviour.
Each hold row would pass through that error path as well as through a verdict, so nothing tells them apart.

### [LOW] BuildView's in-queue counting and no-slot rule are untested

**Location:** internal/dobbyengine/view_test.go#TestBuildView

**Issue:** The only bound row has two NoSlot runs and one ahead task, so removing `ahead++` or letting the held task take a slot leaves it green.

### [LOW] A plan-ahead failure episode can stay open forever

**Location:** internal/battencli/dobbyreads.go:622

**Issue:** `Recover` runs only from `admits`, which is called only while dependencies are pending.
A failure still standing when that stops leaves the slug's episode open, and the next failure for that slug is silent.
The focus asked whether a stale episode stays unrecovered: it does.

### [LOW] lym beam status help omits the plan-ahead lines

**Location:** internal/beamcli/cli.go:343

**Issue:** The help lists open dependencies as a hold without exception and does not name the new bound hold or the ready-ahead line that `dobbyTaskWait` now draws.

### [NIT] The view counts a cap-held task toward the plan-ahead bound

**Location:** internal/dobbyengine/view.go:185

**Issue:** The task is held either way, but its reason can read as the plan-ahead bound when beam.max_runs or the hub cap holds it.

### [NIT] No nested-block row for WritesDiscussion

**Location:** internal/shedbuild/planahead_test.go#TestWritesDiscussion

**Issue:** The `strings.Split(row.BlockPath, "/")` walk over outer blocks is reached by no fixture.

## Rejected

- code-correctness F5, the run_settings refusal's "in that worktree" wording: a non-boolean `beam.plan_ahead` in run_settings is refused at the board write by `configreg`'s `CheckValues` (`CheckLocalValues`), so the lookup's refusal is all but unreachable, and its text already names run_settings.
- code-correctness F6, `judge` reads dependency recipes before the setting: a recipe read fails only for a name the embedded set lacks, which no supported task carries, and the hold is right either way. The cost is at most one Warn of an episode.
- code-tests 3, the front-task row: folded into F2, whose fix adds those rows.

## Holistic notes

- The counts-as-planned rule follows the record literally. Jacquard's main line from Plan-Bouncer's `on_done` runs Dependency-Await → Drift-Await → Drift-Expect → Webster → Parent-Align → Drift-Verify → Code-Bouncer → Drift-Recheck → Describe → PR-Review → Finalize → Friction-Reflect. The plan ring and the code ring sit off it through `on_stuck`.
- Tapestry reads through its Jacquard block. Its Motif block, gated `undiscussed`, is passed over for a discussed entry.
- `TaskSettingChain` for a task with no worktree yet falls back to `boardengine.ParentBeam`, so a beam parent's `beam.plan_ahead` still applies.
- The change description's door, `two-way`, holds. The diff adds a setting and additive view fields, rewrites no record or board format another binary reads, and pushes nothing.
- The blast radius, `dobby`, covers the start step and its view.
- The `Loosened-Check:` trailer on f095f4af8 concerns a test added inside the range. `TestStartReady_PlanAhead`'s rows still fail when the bound, the ended-entry exemption or the in-pass count breaks.

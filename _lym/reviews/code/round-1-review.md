---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/loomshed/aheadcheck.go#startOver
    summary: "startOver removes the verdict record before it clears the board mark, so a failed SetAheadOf(nil), such as ErrOwnerOriginUnreachable on a failed Bolt fetch, leaves ahead_of set with no record; the next call reads no record and never clears it, and the every-dependency-landed path is then Done with a stale ahead_of that countsAsPlanned reads as not planned for every dependent"
    fix: "In internal/loomshed/aheadcheck.go startOver, call p.deps.SetAheadOf(nil) first and p.removeRecord() after it, so a failed clear leaves the verdict record in place and the next call retries both; update the NewAheadCheck and startOver doc comments if they state the order. In internal/loomshed/aheadcheck_test.go TestAheadCheck_Call, add a row that seeds a verdict record, makes the fixture's SetAheadOf seam fail on its first call, and asserts that Call returns an error and the record still holds its verdict. A second Call, with every dependency landed and the seam succeeding, must clear the mark and leave no record."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/loomrecipe/names.go#PastPlanApproval
    summary: "PastPlanApproval follows on_done alone from the plan Bouncer's on_done, so Code-Burler-Review and Code-Burler-Fix, which only Code-Bouncer's on_stuck ring reaches, read as not past approval; a dependency in its code review ring then gets the wait verdict with the reason that it no longer counts as planned, though it was never sent back past approval as D2 means"
    fix: "In internal/loomrecipe/names.go PastPlanApproval, replace the single on_done chain walk with a walk from start over both the on_done and the on_stuck edge of every reached row, never on_reroute, collecting the rows it reaches. The parsed producers carry OnStuck (internal/shedbuild/build.go:67). In jacquard only the Plan and Code ring rows carry on_stuck, so the Plan-Review ring, reached only from Plan-Bouncer's own on_stuck, stays off the walk, and Webster's on_reroute to Plan-Burler-Review is not followed. Reword the doc comment to say the walk follows on_done and on_stuck but never on_reroute, and that the plan's own review ring is never on it. In internal/loomrecipe/recipe_test.go TestPastPlanApproval, add rows {jacquard, Code-Burler-Review, true}, {jacquard, Code-Burler-Fix, true} and {tapestry, Code-Burler-Fix, true}, and keep Plan-Burler-Review and Plan-Burler-Fix false."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomshed/aheadcheck_test.go#TestParseAheadVerdict
    summary: NewAheadVerdictGate, the check session's handoff gate, has no test row for a missing verdict file, an invalid one or a valid one
    fix: "Add a tier0 table test TestNewAheadVerdictGate in internal/loomshed/aheadcheck_test.go over a t.TempDir() holding snapshot directories a and b. Missing verdict file: Passed false and Findings holding \"no verdict file is written\" and \"way forward\". A verdict naming only a: Passed false and Findings holding `dependency \"b\" has no reason`. A verdict with one reason each for a and b: Passed true."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/boardengine/board_test.go#TestAheadOfFollowsRunStatus
    summary: "The writers the diff makes carry ahead_of have no test row: Rename rewriting another entry's ahead_of, RemoveTask and Prune stripping the removed slug, and withoutRunFields clearing it on a Sketch"
    fix: "In internal/boardengine, add one tier0 table test, beside TestAheadOfFollowsRunStatus, over a board seeded with entry x at a run status holding ahead_of [a] and entry a. Rename a to a2: x's ahead_of reads [a2]. RemoveTask a: x's ahead_of is empty. Mark a done and Prune: x's ahead_of is empty. A Sketch of x, through the board path that applies withoutRunFields: no ahead_of. Seed each through aheadSeed-style board.json, as TestSetAheadOf does."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/aheadwiring.go#countsAsPlanned
    summary: countsAsPlanned judges an entry with no recipe field against tapestry through peerRecipe(nil, dependency), while such an entry runs board.default_recipe, which ships as darn; a darn dependency at a row the two recipes share past approval, such as Finalize or Code-Bouncer, counts as planned and makes B yield for snapshot_wait_min on a plan darn never writes, then wait with the wrong reason
    fix: "In internal/loomcli/aheadwiring.go, give countsAsPlanned the recipe as a parameter and have aheadDependencies pass board.RecipeOf(bySlug[slug]). RecipeOf (internal/boardengine/board.go:64) returns the entry's recipe, or the board's DefaultRecipe when it is empty (internal/boardengine/config.go:114). Keep the non-task early return, so a project never reaches the recipe. Drop the peerRecipe call here. Add a tier1 row in TestAheadCheckDeps_OverRealHub: a dependency entry with no recipe, its status at a row darn and tapestry share past approval, reads Planned false. Unverified: the forged hub's board default recipe; set the entry's recipe to darn explicitly if the forged hub's default is not darn."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomshed/aheadcheck.go#writeSnapshot
    summary: "writeSnapshot swallows a planparser.ParsePlan error as not approved, so an approved snapshot plan that fails to parse makes B yield for the whole snapshot wait and then records the reason snapshot plan not approved, with the parse fault never reported"
    fix: "In internal/loomshed/aheadcheck.go, have writeSnapshot return the parse error beside approved=false. Have takeSnapshots carry it per slug, and have awaitApproval give that dependency the reason \"snapshot plan does not parse: <error>\" in place of AheadReasonNotApproved once the wait has passed. An absent plan stays plain not approved. Add a TestAheadCheck_Call row whose snapshot plan holds an overview with approved: true and a Card Index naming a card file the snapshot lacks. The row asserts Yield first and, past the wait, the parse reason."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/recordsreads.go#pairRecordsTip
    summary: when the pair's worktree path exists but pairTaskBranchLocal fails, as on a broken or half-removed worktree whose worktree listing errors, the error is returned without ErrRecordsTipUnreadable, so Ahead-Check fails with a plain error instead of the Stuck with its way forward that D2 gives an unreadable tip
    fix: "In internal/fabricengine/recordsreads.go pairRecordsTip, wrap the pairTaskBranchLocal error as fmt.Errorf(\"%w: read the task branch of the pair %q: %v\", ErrRecordsTipUnreadable, slug, err), the same form as the other unreadable-tip branches."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/recordsreads_integration_test.go#TestSlugRecordsTags
    summary: PairRecordsSnapshot's fetch by SHA of an origin tip the records repository lacks is never reached, since the test deletes only the local branch and the tip commit stays in the object store
    fix: "In the PairRecordsSnapshot subtest of TestSlugRecordsTags, after removing the pair, push a new commit onto the slug's records branch on origin from a separate clone. Then assert that PairRecordsSnapshot returns that commit as Tip with FromOrigin true, and writes no local branch. Unverified: which gitkit or hubforge helper clones the hub's records origin; the fixer must find one, or clone with gitkit.Git into t.TempDir()."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/aheadwiring_integration_test.go#TestAheadCheckDeps_OverRealHub
    summary: countsAsPlanned's refusal of a dependency that carries its own ahead_of has no test row
    fix: "In the first subtest of TestAheadCheckDeps_OverRealHub, with the dependency back at Webster, call board.SetAheadOf(dependency, []string{landed}). Assert that Dependencies() gives the dependency Planned false, then clear it with board.SetAheadOf(dependency, nil) in a t.Cleanup."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/aheadwiring_integration_test.go#TestAheadCheckDeps_OverRealHub
    summary: SetAheadOf's git path, a pull then a commit named board ahead_of of the slug, and its no-change return over that path have no test row; TestSetAheadOf runs with git skipped
    fix: "In the mark subtest of TestAheadCheckDeps_OverRealHub, which drives SetAheadOf over a forged hub, also assert that the board repository's HEAD subject reads \"board: ahead_of of <caller>\". Then call deps.SetAheadOf with the same list again and assert that HEAD did not move. Unverified: whether the forged hub's board runs with git and push enabled; if it skips git, place the rows where a hubforge board with git runs."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedrecipe/entries_aheadcheck.go#AheadCheckTable
    summary: the Ahead-Check seat sets no ConfigRole, so its session loads no agents.yaml skill list or effort, while every other loom and drift seat table names its role
    fix: "Add a RoleAheadCheck role to internal/agentconfig/config.go's role list and give it a skill list in the agents.yaml the agentconfig package loads, since Start refuses a role with no list (internal/shuttleengine/spec.go:162). Set ConfigRole: agentconfig.RoleAheadCheck on the seat in AheadCheckTable. Unverified: the agents.yaml file and any role-list test that must name the new role; the fixer must find both beside internal/agentconfig/config.go."
  - id: F12
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius names loom, but the diff can also break the board: it reroutes SetStatusPushed, which every landing's done mark takes, through the new writePushed, and it changes board.json's entry shape and its README and design-doc rendering"
    fix: "In _lym/landing/summary.md, change the line to \"**Blast radius:** hub\", one word covering both the loom runs and the board the diff changes."
  - id: F13
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/raddlefile.go#EndRaddleEntry
    summary: "The boardengine doc says any write that leaves an entry with no run status clears ahead_of, but EndRaddleEntry sets done directly and skips clearEndedRunFacts"
    fix: "In internal/boardengine/raddlefile.go EndRaddleEntry, call clearEndedRunFacts(&store.tasks[i]) after setting the done status. draft.go needs no change: it drafts only an entry whose status is empty, which already holds no ahead_of."
---

### [BLOCKING] A failed mark clear on entry leaves a stale ahead_of no later call clears

**Location:** internal/loomshed/aheadcheck.go#startOver

**Issue:** `startOver` runs `removeRecord` first, then `SetAheadOf(nil)`.
`SetAheadOf` brings the Bolt up to date with origin before it writes.
A failed fetch returns `ErrOwnerOriginUnreachable` with nothing written (`internal/boardengine/board.go` `writePushed`).
By then the record holding the verdict is gone, so the next call reads no record and takes the "kept record" path.
That path never clears the mark again.
When every dependency has landed by then, `Call` returns Done with the board still marking the run as planning ahead.
D2 asks the entry step to clear the mark, and D9 ties the mark to the record.
The stale mark also spreads: `countsAsPlanned` treats any dependency carrying `ahead_of` as not planned.
Every run that depends on this one then gets the wait verdict for the rest of this run's life.

### [BLOCKING] PastPlanApproval leaves the Code-Review ring rows out of "past approval"

**Location:** internal/loomrecipe/names.go#PastPlanApproval

**Issue:** The walk starts at Plan-Bouncer's `on_done` and follows `on_done` only: Drift-Await through Friction-Reflect.
Code-Burler-Review and Code-Burler-Fix are reached only through Code-Bouncer's `on_stuck` (`contracts/recipes/jacquard-recipe.yaml`), so both read false.
A dependency in its code review ring is long past plan approval, often for hours, and was never sent back.
Yet `countsAsPlanned` reports it not planned, and B gets the wait verdict with the reason "dependency no longer counts as planned" and no check session.
D2 keeps that branch for a dependency sent back past approval.
`TestPastPlanApproval` has no ring row, so the gap is unpinned.

### [MEDIUM] NewAheadVerdictGate has no test

**Location:** internal/loomshed/aheadcheck_test.go#TestParseAheadVerdict

**Issue:** The gate decides whether the check session may hand off.
Its missing-file findings, its invalid-file findings and its pass are driven by no test.
A broken gate would hand off an unparseable verdict, and `Call` would then fail with a hard error.

### [MEDIUM] The writers that carry ahead_of have no test row

**Location:** internal/boardengine/board_test.go#TestAheadOfFollowsRunStatus

**Issue:** The diff makes four writers carry the field: `renameSlug` rewrites `ahead_of`, `removeEntry` and `Prune` strip a gone slug, and `withoutRunFields` clears it.
D9's "every other board writer carries the field" rests on these, and none of them is pinned.

### [LOW] An entry with no recipe is judged against tapestry, not the board's default recipe

**Location:** internal/loomcli/aheadwiring.go#countsAsPlanned

**Issue:** `peerRecipe(nil, dependency)` maps an empty recipe to tapestry (`internal/loomcli/peers.go:263`).
The board runs such an entry under `board.default_recipe`, which ships as `darn` (`internal/boardengine/template.yaml:3`).
Darn shares row names past approval with tapestry: Drift-Await, Code-Bouncer, Describe, PR-Review and Finalize.
Such a darn dependency counts as planned, and B yields for the whole snapshot wait on a plan that never comes.
It then records the reason "snapshot plan not approved" instead of getting the wait verdict at once.

### [LOW] A snapshot plan that fails to parse is reported as not approved

**Location:** internal/loomshed/aheadcheck.go#writeSnapshot

**Issue:** `writeSnapshot` returns `false, nil` on a `ParsePlan` error.
An approved plan with a parse fault yields for the whole snapshot wait.
It then gets the reason "snapshot plan not approved", which misstates the cause and hides the fault.

### [LOW] A broken standing worktree is a hard error, not the Stuck D2 gives an unreadable tip

**Location:** internal/fabricengine/recordsreads.go#pairRecordsTip

**Issue:** Every other unreadable-tip branch wraps `ErrRecordsTipUnreadable`.
The `pairTaskBranchLocal` error, reached when the worktree path exists but its listing fails, does not.
`takeSnapshots` then returns a plain error instead of the Stuck with its way forward.

### [LOW] The fetch-by-SHA branch of PairRecordsSnapshot is untested

**Location:** internal/fabricengine/recordsreads_integration_test.go#TestSlugRecordsTags

**Issue:** The origin subtest deletes only the local branch.
The tip commit stays in the object store, so `SHAExists` is true and `FetchWithArgs` never runs.

### [LOW] countsAsPlanned's ahead_of branch is untested

**Location:** internal/loomcli/aheadwiring_integration_test.go#TestAheadCheckDeps_OverRealHub

**Issue:** No row drives a dependency that carries its own `ahead_of`.
That branch decides that a run planning ahead of its own dependencies is not planned.

### [LOW] SetAheadOf's commit and its no-change return over git are untested

**Location:** internal/loomcli/aheadwiring_integration_test.go#TestAheadCheckDeps_OverRealHub

**Issue:** `TestSetAheadOf` runs with git skipped.
The commit path through `PullThenCommitWritten`, including a `write` that returns no paths, is driven only by the tier1 mark subtest.
That subtest asserts the field and not the commit.

### [LOW] The Ahead-Check seat names no agents.yaml role

**Location:** internal/shedrecipe/entries_aheadcheck.go#AheadCheckTable

**Issue:** With an empty `ConfigRole`, the session's skill list is the seat's own `Skills`, here none (`internal/shuttleengine/spec.go:161-165`).
Every loom and drift seat table sets a role, for example `ConfigRole: agentconfig.RoleDriftJudge` at `internal/driftengine/judge.go:204`.
This check session alone cannot be given skills or an effort through agents.yaml.

### [LOW] The blast radius names less than the diff can break

**Location:** _lym/landing/summary.md

**Issue:** The diff moves `SetStatusPushed`, which every landing's done mark takes, onto the new `writePushed`.
It also adds a field to board.json entries and changes the README At cell and design-doc metadata line.
A defect there breaks the board for every run, not loom alone.

### [NIT] EndRaddleEntry skips the ahead_of clear the boardengine doc promises

**Location:** internal/boardengine/raddlefile.go#EndRaddleEntry

**Issue:** The new doc text says any write that leaves an entry with no run status clears `ahead_of`.
`EndRaddleEntry` assigns `done` directly and does not.
A raddle entry carries no mark today, so only the doc's promise is broken.

## Rejected

- Lens code-correctness F5 (snapshots rewritten under a live check session on a reinvoke): the race is narrow. The verdict gate re-checks the file against the rewritten snapshot slugs. The only divergence is a dependency tip that moved during the interruption. Not worth a design change here.
- Lens code-correctness aside on `FetchWithArgs` and the remote-refs lock: a fetch by SHA writes no remote-tracking ref. The pattern locks only writes of remote-tracking refs, and the file's existing fetches by SHA (`internal/fabricengine/recordsreads.go`, the archive and branch-file reads) take no lock either.
- Lens code-affected-set finding 2, the `draft.go` half: `draft.go` drafts only an entry whose status is empty, which `normalizeTask` and `SetStatus` already left without `ahead_of`. Only the `EndRaddleEntry` half is kept, as F13.
- Lens code-tests finding 6, the boardengine half: the shared `writePushed` pull, commit and push are the `SetStatusPushed` path. Only the `SetAheadOf`-specific no-change return and commit message are kept, as F10, in the tier1 test that already drives the real board.

Focus entries, each driven to a verdict:

- startOver and writeVerdict on a failed or unreachable push: F1. A failure in `writeVerdict` after the record is written converges, because the next entry removes the verdict record and clears the mark.
- A stale verdict file, snapshot or record taken as this pass's result: not a defect. The MultiLLM producer archives stale outputs on every fresh spawn (`internal/shedadapters/multillm.go`), and `takeSnapshots` clears the snapshots before every read.
- The yield path: not a defect. The record and snapshots lie under loom's durable directory, which counts as run records. Batten's re-step check ignores uncommitted paths there, and the first-yield time survives on the worktree to the re-call. The re-call past Run-Shed's respawn cap is left to the next part.
- writeSnapshot and ParsePlan on the top-level files: `ParsePlanFrom` reads only the overview and the top-level card files, so a real approved layout parses. The faults are F6 (a parse error) and F7 (a broken standing worktree); a missing plan is correctly unapproved.
- PastPlanApproval per recipe and row: F2 (the Code-Review ring) and F5 (an empty recipe). The park rows do not exist yet. The batten rows (Run-Shed, Land) show only around a child run's start and end.
- pairRecordsTip local against origin: F7. The way forward is the one the board entry names.
- The ahead_of writers and ending paths: cancel, discard and landing clear it through `SetStatus` and `normalizeTask`, and replay's `changeEntry` and `addEntry` normalize it. The only gap is F13. `SetAheadOf`'s refusal of a non-run status cannot fail a run at Ahead-Check, whose entry carries a run status from batten's claim onward.
- The two Loosened-Check trailers: both hold. Batten wires no Ahead-Check row, and the AheadCheck entry fills `SnapshotWait` and `Now`, so an unwired seam the row reads is still caught.
- The change description: its claims match the diff, except the blast radius, F12.

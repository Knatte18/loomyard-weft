---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/boardengine/foreign.go#foreignRecordPaths
    summary: "Whether a task may start, and what the tracked README renders, rest on foreign-waits.json, a never-tracked .lym file that a fresh machine cannot rebuild. Once the other hub prunes a done entry, the done fact survives only in that file. This breaks PATTERN-lym-files: 'Nothing a run, the orch or a landing depends on lives only under .lym', and .lym holds only rebuildable caches."
    fix: "Keep each waited-on entry's seen-done fact and last handle in tracked board state, so every machine judges and renders the wait alike and a lost cache cannot turn a landed wait into 'gone'. One way: make the record a tracked file of the Bolt checkout. Name it in internal/lymdirs and internal/fabriclayout as tracked, not under HubScratchDir. Write it from DobbyForeignWaits through a new Board method that runs inside boardCriticalSection, as Rerender does, so the board's commit and push carry it. Then remove the foreign-waits.json clause from the .lym cache list in pattern/PATTERN-lym-files.md. The other way: keep only the transient read state (unread mark, read_at) in the .lym cache and store the done fact in tracked state. Unverified: whether boardCriticalSection's commit (the board's Sync path) stages a Bolt file other than board.json and the rendered outputs. The fixer reads that path before choosing where the tracked file sits."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/battencli/foreignwaits.go:141
    summary: "When Board.Rerender fails after RefreshForeignRecord has written a changed record, no later tick redraws the board files. The next refresh compares against the record already written, so changed stays false and the After cells and layers stay stale until an unrelated board write renders."
    fix: "In DobbyForeignWaits, make the render's trigger survive a failed render. Hold the refreshed record unwritten until Rerender succeeds: split RefreshForeignRecord so it returns the refreshed record and the changed flag first, and write the record after the rerender. Or keep a 'render owed' mark in the record that only a successful Rerender clears, and rerender while it stands. Return the render failure under its own wrapped error, as now, so the next tick tries the render again."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/battencli/foreignwaits.go#readHubBoard
    summary: "The goal asks that a hub on another machine is read from its Bolt repository's origin, fetched on the dobby's queue pass. No change builds this. The departure is stated only in the change description (follow-up note foreign-wait-origin-read), with no ruling. lym creel hubs lists only this machine's hubs (internal/creelcli/hubsverb.go:52), so under the goal's own write rule that case cannot arise."
    fix: "Leave the code in place and defer the finding to the run's parent. The parent either rules that the other-machine clause cannot arise while only hubs lym creel hubs lists may be named, accepting the follow-up note, or asks for the origin read to be built in this task."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/foreign.go#Refreshed
    summary: "A foreign entry is judged done by its status alone (isDone, store.go:528). A plain project on the other hub whose landing members are all done but whose status was never set keeps the wait open for ever, although that hub's own Dependencies counts the project as met."
    fix: "In ForeignRecord.Refreshed, build NewDependencies(board.Entries) once per hub board. In the index >= 0 branch, count the entry done when isDone(entry) holds or, for an entry of KindProject, when that index's met(slug) holds. Keep the index < 0 branch as it is, since met reports a missing slug as met. Add a row to TestForeignRecordRefreshed: a plain project, no status, with every landing member done, which reads done."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/boardengine/foreign.go#Shown
    summary: "The goal says After and list --text show another hub's entry by its current handle, never by its slug. Until a dobby first reads that hub's board, Shown names the entry by its slug (ten:standing-approval (unread)), and with no dobby running it stays so."
    fix: "Seed the record at the write that adds the dependency. Give boardengine.Config a reader of a hub's entries beside ForeignHub, and wire it in boardcli/cli.go to the same hub lookup readHubBoard uses (creelcli.HubPathOf, then boardengine.ReadTasks of fabriclayout.BoardDir). After the write's save, refresh the record for the new references, so the first render already shows the handle. Or the parent accepts the slug before a first read."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/foreignwaits.go#foreignWaits
    summary: "A wait told 'gone' that reads open again keeps 'gone' in the told memory. If the entry is removed a second time, no line goes to the orch."
    fix: "In daemon.foreignWaits, delete told[wait.Ref] for each wait whose State is boardengine.ForeignOpen before the memory is written. Extend TestForeignWaits with gone, then open, then gone again, and expect the gone line twice."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/foreignwaits.go#foreignWaits
    summary: "If the final UpdateState fails after a line was posted, the told state is lost and the same line goes to the orch again every tick until the write succeeds. The ReadState and UpdateState failures warn through plain logger.Warn on every tick, not once per episode."
    fix: "In daemon.foreignWaits, write each told state to the state record right after its post succeeds (one UpdateState per posted line), not once after the loop. Guard the ReadState and UpdateState warnings with a package-level logger.Episode, as foreignWaitReads guards the read."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardcli/doc.go:73
    summary: "The package doc says list --text ends a waiting entry's row with 'after' and those slugs. The cell now names another hub's entry by shortname and handle, such as ten:T3."
    fix: "In internal/boardcli/doc.go:73, say the row ends with `after` and the names of its unmet dependencies: a slug of this board, or another hub's entry as its shortname and handle, such as `ten:T3`."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/doc.go:23
    summary: "The package doc states two rules the diff now overrides. Line 23 says a dependency on a note is met only once the note is promoted and lands, whatever its status, which a closed user note now meets. Lines 371-372 say a dependency the board no longer holds is met and that the After cell lists it by its slug, which another hub's entry does not follow."
    fix: "In internal/boardengine/doc.go, line 23: add the operator-step exception there, that a user note closed done meets it. Lines 371-372: limit both sentences to dependencies on this board's own entries, and say a dependency on another hub's entry stays pending until the record holds it done and is named by its shortname and handle."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:536
    summary: "The overview says the README renders one section per note type label, Sketches first. render.go leadingNoteTypes now puts the Operator steps section first."
    fix: "In docs/overview.md:536, say the note sections start with Operator steps, then Sketches."
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/starts.go:38
    summary: "The TaskView.PendingDependencies field doc says it holds the slugs of the entries the task depends on that are not done. It now also holds another hub's entries as <hub shortname>:<slug>."
    fix: "In internal/dobbyengine/starts.go:38, say it holds the task's dependencies that are not met, each a slug of this board or `<hub shortname>:<slug>` for another hub's entry."
---

### [BLOCKING] The record of other hubs' entries is board state kept only in a never-tracked .lym file

**Location:** `internal/boardengine/foreign.go#foreignRecordPaths`

**Issue:** `foreignRecordPaths` places the record at `fabriclayout.ForeignWaitsFile`, which is `HubScratchDir(hub)/foreign-waits.json`. It is a never-tracked file in the Bolt checkout's `.lym`, and the diff adds it to the cache list in `pattern/PATTERN-lym-files.md`.
That record alone decides several things:
- whether a wait on another hub's entry is met (`Dependencies.metBelow`), and so whether `DobbyTasks` lets a task start;
- what the tracked `README.md` renders, both the After cells and the layers (`RenderToDisk` reads it through `readForeignRecordLogged`).

The record cannot be rebuilt.
Once the other hub prunes an entry the record saw done, only the record holds that fact.
A fresh machine, a lost `.lym`, or an owner-machine move reads such an entry as `gone`, which `Refreshed` sets when no read saw it done.
The landed wait then holds its task for ever and posts the orch a removed-unbuilt line.
The change description admits that case.

PATTERN-lym-files says "Nothing a run, the orch or a landing depends on lives only under `.lym`. Decisions, landings, stop reports and board state are always in git."
It also says never-tracked state is "a delivery path or cache that a fresh machine starts without".
This record is neither.
It also makes the tracked README depend on the machine that last rendered it: a machine that has not read hub `ten` renders `ten:standing-approval (unread)` in layer A, while one that has renders `ten:T3` as Ready.
Each board write from another machine flips the pushed files.

### [MEDIUM] A failed rerender after a changed refresh is never retried

**Location:** `internal/battencli/foreignwaits.go:141`

**Issue:** `RefreshForeignRecord` writes the refreshed record under its lock, then reports `changed`.
`DobbyForeignWaits` rerenders only when `changed` is true.
When `board.Rerender()` fails, the record already holds the new state.
The next tick's refresh compares against that state, so `changed` is false and nothing calls `Rerender` again.
The board files keep the stale After cells and layers until an unrelated write renders them.
The failed read also returns an error, so `daemon.foreignWaits` posts none of that tick's lines.

### [MEDIUM] Reading another machine's hub from its origin is not built

**Location:** `internal/battencli/foreignwaits.go#readHubBoard`

**Issue:** The goal says a hub on another machine is read "from its Bolt repository's origin, fetched on the dobby's queue pass".
`readHubBoard` resolves only through this machine's hub registry, and `listedHub` refuses any hub the registry lacks.
The writer's reasoning holds in the code: `lym creel hubs` lists only this machine's hubs (`hubsverb.go:52`, `records.Live()`), so the two goal clauses conflict.
The departure is not recorded as a ruling, and only the parent can settle it.

### [MEDIUM] A foreign plain project whose members all landed never ends the wait

**Location:** `internal/boardengine/foreign.go#Refreshed`

**Issue:** `Refreshed` judges a found entry done by `isDone`, which reads the status alone (`store.go:528`).
Under the board's own rule (`dependency.go` `metBelow`), a plain project is met when its status is done or when every landing member is done.
A wait on such a project of another hub reads `open` while its own hub counts it landed.

### [LOW] Another hub's entry is named by its slug until a dobby first reads its board

**Location:** `internal/boardengine/foreign.go#Shown`

**Issue:** The goal asks that After and `list --text` show the entry by its current handle, "never by its slug".
Before a first read the record has no handle, so `Shown` returns `ten:<slug> (unread)`, and `TestForeignWaitsOnTheBoard` pins that.
With no dobby running, the slug stays shown.

### [LOW] A wait that comes back and is removed again is not told a second time

**Location:** `internal/dobbyengine/foreignwaits.go#foreignWaits`

**Issue:** `owedForeignNotices` owes nothing for an open wait, and `told` changes only for a posted line.
So after gone, then open, then gone, the memory still holds `gone` and the second removal posts no line.

### [LOW] A failed memory write repeats the posted line every tick

**Location:** `internal/dobbyengine/foreignwaits.go#foreignWaits`

**Issue:** The told memory is written once after every post.
When that `UpdateState` fails, the next tick owes and posts the same lines again.
Both failure warnings log on every tick rather than once per episode, unlike the read failure.

### [LOW] boardcli's package doc still says the after cell lists slugs

**Location:** `internal/boardcli/doc.go:73`

**Issue:** The doc reads "with `after` and those slugs", but `afterText` now prints `BriefTask.After`, which names another hub's entry as `ten:T3`.

### [LOW] boardengine's package doc contradicts the user-note and foreign-dependency rules

**Location:** `internal/boardengine/doc.go:23`

**Issue:** Line 23 says a note dependency is met only once promoted and landed "whatever its status", which a closed user note now meets.
Lines 371-372 say a dependency the board no longer holds is met and is listed by its slug.
A `<hub>:<slug>` dependency is held by no entry, yet it stays pending and is named by its handle.

### [LOW] The overview still puts Sketches first among the note sections

**Location:** `docs/overview.md:536`

**Issue:** `leadingNoteTypes` is now `{UserType, SketchType, researchType}`, so the README's Operator steps section comes before Sketches.

### [NIT] The PendingDependencies field doc names slugs only

**Location:** `internal/dobbyengine/starts.go:38`

**Issue:** `DobbyTasks` now fills the field with `<hub shortname>:<slug>` values too, judged by the foreign record, while the doc still says "the slugs of the entries the task depends on that are not done".

## Rejected

- code-correctness F3 (a rename re-judges an existing foreign dependency as new): `boardCriticalSectionRollingBack` calls `renameSlug(loaded, r.From, r.Task.Slug)` (`board.go:211`) before `checkForeignWaits` runs (`board.go:261`). So `held` is already keyed by the new slug, and a rename adds no dependency.

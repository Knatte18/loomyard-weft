---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-affected-set
    location: contracts/orchrole/role-autonomy.md:193
    summary: The goal's point that full auto's release of buildable notes skips a parked entry is built only for the dobby triage line of bug notes; the orch's full-autonomy release pass, which makes and releases a task from every buildable note and releases every draft task, still has no rule to skip a parked entry or one under a parked project.
    fix: "In contracts/orchrole/role-autonomy.md, under `### Releasing every other note`, extend the bullet at line 193 that skips a Sketch and an `outsider_text` note with a sentence such as: \"Skip, too, a note or draft task whose `lym board list` entry carries `parked`: the operator parked it or its project, and only the operator lifts a park.\" In the paragraph at lines 146-147, add a parked entry to what full leaves waiting, beside a note or draft task that waits on something outside lym. In the project-release bullet near line 225, say that a project with a parked draft member waits, since its release refuses the whole write. Unverified: whether a stencil or prompt test pins this file's prose; run the gate for the package that renders it (internal/orchengine) after the edit."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/park.go#Parks.Of
    summary: A front task under a parked project stands under no park, so any session can release it and dobby can start it, while the goal says set-status refuses to release any member of a parked project and dobby starts no run for one; the exemption is the writer's own design call, and no added entry licenses it.
    fix: "The parent rules between two choices. (a) Keep the goal as written: delete the `if current.Front { return \"\", \"\" }` branch in `Parks.Of` (internal/boardengine/park.go), drop the front-task sentence from its doc comment, from the `# Park` section of internal/boardengine/doc.go and from the dobby start rule in internal/dobbyengine/doc.go, and turn the `TestParkGuards` row \"the operator releases a parked project's front task\" into a refusal row and the `front-fix` want in `TestListTasksBrief_CarriesPark` into `{\"waits for a kernel\", \"area\"}`. (b) Accept the exemption as a ruling, so a front task under a parked project keeps running, and leave the code as it stands."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/boardengine/replay_test.go:640
    summary: No test pins the new parked row of replayFields; without that row a replayed commit that only parks an entry would read as no change, and the operator's park, with the release refusal and the dobby hold it carries, would be lost.
    fix: "Add one row to `TestFabricReplay`'s table beside `BeamColorOnlyTheCommitChangedLandsOnABeamOriginLacksItOn` (internal/boardengine/replay_test.go): base, origin and parent `oneEntry`, commit `[]Task{replayEntry(\"a\", withParked(\"waits for a kernel\"))}`, `wantEntries: map[string]string{\"a\": \"a\"}`, and a check that `got[\"a\"].Parked` is the literal \"waits for a kernel\". Add `withParked` beside the test file's other replayEntry options such as `withBeamColor`. Unverified: that the row fails once the parked row is removed from replayFields; confirm it by removing the row locally, running the test, and restoring it."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:29
    summary: "The change description says the release refusal sits in the write section so no write path releases a parked task, but a replayed local commit runs no park check: a release made before origin took a park lands beside that park, with only dobby's hold standing between it and a run."
    fix: "In the `## Design decisions` bullet of _lym/landing/summary.md that opens \"The release refusal sits in the write section\", replace \"so no write path releases a parked task\" with \"so every local write is judged; a replayed commit whose release meets a park origin took meanwhile lands as a field merge, and dobby holds the task\"."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: plugins/ly/skills/board/SKILL.md:31
    summary: The board skill lists what lym board list and get carry and what a --text row shows, and it names neither the parked and parked_by fields, the parked upsert key, nor the parked and parked-by row suffix the diff adds.
    fix: "In plugins/ly/skills/board/SKILL.md, after the line at 31 on `queue`, add that `lym board list` carries `parked`, the reason of the park an entry stands under, its own or its nearest parked project's, and `parked_by`, the entry carrying it, and that only the operator sets or lifts `parked` with `lym board upsert`. After the `q<n>` line near 175, add that a `--text` row ends with `parked: <reason>` for an entry's own park and `parked by <project>` for its project's."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbyreading_test.go:88
    summary: Nothing pins that DobbyTasks fills TaskView.Parked from the board's parks; a broken wiring would let dobby start a task released before its park, and TestReadyToStart alone would not catch it.
    fix: "In `TestDobbyTasks_ReadsDependenciesAndParent` (internal/battencli/dobbyreading_test.go), give the released task's board entry a `parked` reason, or put it in a project that carries one, and assert that its view's `Parked` equals that literal reason. Unverified: that the test's board fixture accepts a `parked` key as written; it decodes through boardengine's Task, which now knows the field."
---

### [BLOCKING] The orch's full-autonomy release pass does not skip a parked entry

**Location:** `contracts/orchrole/role-autonomy.md:193`

**Issue:** The goal asks that "full auto's release of buildable notes skips them".
Under `full`, the orch's contract has it make and release a task from every buildable note, enhancement and research notes alike, and release every draft task (`role-autonomy.md:146-147`, `:179-181`).
The diff filters only the dobby triage line, which lists bug notes alone.
The skip list at line 193 names a Sketch and an `outsider_text` note, never a parked one, so each full-autonomy pass walks into the board's park refusals instead of skipping the entry.
A parked draft member also makes the project release refuse its whole write (`projectrelease.go`, `setStatusReleasingProject`), which the contract's project-release bullet does not foresee.

### [MEDIUM] A front task escapes its parked project's park without a ruling

**Location:** `internal/boardengine/park.go#Parks.Of`

**Issue:** `Parks.Of` returns no park for a front task that has none of its own, so `checkParkedReleases` passes its release and dobby's `heldByEntry` does not hold it.
The goal makes no exception for front tasks.
The change description gives the exemption as the writer's design decision, and the record carries no added entry for it, so the parent rules on it.

### [MEDIUM] The replay's new parked field row is untested

**Location:** `internal/boardengine/replay_test.go:640`

**Issue:** `replayFields` gains a `parked` row (`replay.go:223`), and `TestFabricReplay` asserts single-field rows such as `beam_color` and `released`, but none for `parked`.
Losing the row would drop an operator's park on every replayed commit that only parks, which corrupts the board record the release refusal and dobby's hold read.

### [LOW] The change description overstates the release refusal's reach

**Location:** `_lym/landing/summary.md:29`

**Issue:** The replay applies commits through `replayRun` and saves at `replay.go:595` with no call to `checkParkedReleases`; it checks run locks alone (`replay.go:764`, `:791`).
A commit that released a task locally, replayed onto an origin where the operator parked it meanwhile, lands both fields.
Dobby's hold still stops the run, so the code is acceptable, but the description's claim that no write path releases a parked task does not hold.

### [LOW] The board skill does not describe the park

**Location:** `plugins/ly/skills/board/SKILL.md:31`

**Issue:** The skill documents the listing's fields and the `--text` row, `parent_beam`, `queue` and `q<n>` among them, and the diff adds `parked`, `parked_by` and two row suffixes it never mentions.

### [LOW] DobbyTasks's park wiring is untested

**Location:** `internal/battencli/dobbyreading_test.go:88`

**Issue:** `TestReadyToStart` pins `heldByEntry` on a hand-built `TaskView`, but no test reads a board through `DobbyTasks` and checks `Parked`, the path that holds a task released before its park.

## Rejected

- lens:code-correctness, a parked front task stalls its worktree's other starts: a front task runs ahead of every other start of its worktree by design, and an adopt-held front task holds the worktree the same way, so holding the others while the operator parks the front task is the front rule working, not a defect.
- lens:code-tests, no test of `bugNotes` sets `NoteView.Parked`: a broken wiring only lists a parked note in the triage line, while the board still refuses its release, so it guards nothing the rubric counts as critical, and the lens itself proposed no change.
- lens:code-affected-set, part of F1 asking the project release to skip parked members: the goal asks for no change to the project release, and refusing the whole write keeps the existing one-failing-member rule; the contract edit in F1 covers the orch's side.

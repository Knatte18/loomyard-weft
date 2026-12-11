---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: docs/research/bug-hunt-fabric.md:7
    summary: The change fixes five faults the bug-hunt-fabric study filed, yet leaves the study's preamble outcome and its index entry saying nothing has acted on the study, against PATTERN-research-preamble.
    fix: "In docs/research/bug-hunt-fabric.md, keep `status: open` and replace the outcome text with one that opens `open;` and names the five fixed faults by their slugs from the report's own table (board-note-slug-path-escape, board-write-error-after-save, board-replay-skips-write-checks, boardserve-refuses-landed-write, boardserve-exit-skips-drain), saying the other filed faults stay open. In docs/research/README.md:60, replace `Outcome: open; nothing has yet acted on the study.` with the same outcome text. Leave the rest of the report as it is. cmd/lym/researchpreamble_test.go checks that the two outcomes agree with the status."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/boardengine/replay.go#changeEntry
    summary: A replayed change of a project's kind takes the project off origin's board with its open members left naming it, because changeEntry runs no project removal rule; the record's fix asks for the write rules on each replayed change, and checkRemovedProject's own doc counts a kind change as a removal.
    fix: "In replayRun.changeEntry (internal/boardengine/replay.go), after `after[index] = incoming` and before checkRunLocks, when `origin.Kind == KindProject && incoming.Kind != KindProject`, call `checkRemovedProject(commit.Slug, after)` and on error `r.refuse(commit.Slug, label, err)` and return. Add a row to TestFabricReplay in internal/boardengine/replay_test.go: base, origin and parent hold project p and member a with project p; the commit changes p's kind to task; want p refused with \"open members\" and p still a project."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/doc.go:546
    summary: The record's fix for the replay asks to run the write rules the doc names on each replayed change; the diff instead runs the slug and project removal rules only and rewrites the replay docs to say the promotion, park, task-creation and raddle store rules run only on a direct write, a narrowing no ruling records.
    fix: "This needs the run parent's ruling, since the record's Rulings section is empty. Choice one: accept the narrowing as the diff documents it (replay.go header lines 6-8, doc.go lines 543-546, and the reason in _lym/landing/summary.md Design decisions). Choice two: run the remaining rules in replay too, checkDiscussedPromotion, checkNewSlugs with the pair slug rule for added tasks and projects, checkParkChanges and checkTaskCreation, judged against origin's entries, and restore the doc line that every replayed change passes the board's own write checks."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/replay.go:804
    summary: A replayed commit that removes a project together with its open members has the project's removal refused, since removals replay in parent order and checkRemovedProject judges a state where the members the same commit removes are still on origin; a direct write judged the final state and accepted it.
    fix: "Make removeEntry judge the project rule against the entries the commit keeps. In the replay loop (replay.go, the `for _, before := range parentTasks` loop that calls run.removeEntry), pass inCommit to removeEntry, and in removeEntry call checkRemovedProject on a copy of `after` without each task whose slug is in parent but not in inCommit (that is, one the same commit removes). Add a TestFabricReplay row: base, origin and parent hold project p before member a with project p; the commit holds neither; want both removed and nothing refused."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/boardengine/doc.go:134
    summary: The slug-rule doc says a slug stored before the file-name rule keeps taking writes, but checkRenders refuses every write to the board while such an entry has a body or is a project and its file name leaves the board directory; only a write that renames or removes the entry lands, as the commit message and TestStoredSlugNamingAPathOutsideTheBoard state.
    fix: "Replace doc.go line 134 with: `A board storing a slug from before the file-name rule takes a rename or removal of its entry.` followed by `While that entry renders a file outside the board directory, as one with a body or a project does, every other write is refused before its save.` Keep line 135 as it is."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/boardserve/run.go:113
    summary: Once ShutdownBound passes, http.Server.Close closes connections but does not wait for handlers, so a handler blocked in the board write section keeps running after Run releases the lock; the Run doc and the package Lifecycle doc say the requests are closed before the release, which reads as their ending.
    fix: "Keep the code. In the Run doc (internal/boardserve/run.go:113-115) add after the ShutdownBound line: `A handler still running then, such as one waiting on the board's write lock, may outlive the lock's release.` In internal/boardserve/doc.go's Lifecycle paragraph, after `it closes those still open once the shutdown bound passes`, add the same sentence."
  - id: F7
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/board.go:265
    summary: A render that fails at the disk after the save, such as a full disk in RenderToDisk's WriteFile, is still reported as a failed write although board.json and the decision records changed, the record's harm for bug 2; the diff checks only the in-memory render before the save, and only the change description names the gap.
    fix: "This needs the run parent's ruling. Choice one: accept the gap as _lym/landing/summary.md Design decisions names it. Choice two: take the record's other option for the post-save render too, returning the saved write's result with a render warning instead of an error from boardCriticalSectionRollingBack when RenderToDisk fails after the save."
---

### [BLOCKING] The bug-hunt study's preamble and index entry are not updated

**Location:** `docs/research/bug-hunt-fabric.md:7`, `docs/research/README.md:60`

**Issue:** `PATTERN-research-preamble` binds a change that acts on a study to update its preamble and index entry in the same change.
The report's table files all five faults this diff fixes, and its preamble still reads `open; nothing has yet acted on the study.`
The diff touches no file under `docs/`.

### [MEDIUM] A replayed kind change leaves a project's open members dangling

**Location:** `internal/boardengine/replay.go#changeEntry`

**Issue:** `changeEntry` runs normalization, `validateWrite` and the run lock only.
A direct write refuses taking a project off the board by a change of kind (`project.go:46-53`), and the replay does not.
The record's goal names the project rule among the rules the replay skips, and asks for them on each replayed change.

### [MEDIUM] The replay docs were narrowed instead of the rules being run

**Location:** `internal/boardengine/doc.go:546`

**Issue:** The record's fix asks to run the write rules the doc names on each replayed change.
The diff rewrites the replay header and the package doc to name a smaller set, and its reasons live only in the change description.
Some of those rules judge the writing session, which a replay of another machine's commit cannot judge, so the choice is the parent's.

### [LOW] Replayed removal of a project with its members is refused

**Location:** `internal/boardengine/replay.go:804`

**Issue:** The removal loop runs in parent file order, so the project's check still sees members that the same commit removes, which yields a spurious "open members" refusal.
Before the diff the removal landed.

### [LOW] The slug-rule doc says a stored escaping slug keeps taking writes

**Location:** `internal/boardengine/doc.go:134`

**Issue:** `checkRenders` refuses every write while a stored entry renders a file outside the board directory.
The commit message says so, but the package doc claims the opposite.

### [LOW] Run's docs imply requests end before the lock release

**Location:** `internal/boardserve/run.go:113`

**Issue:** `http.Server.Close` does not wait for handler goroutines, so a write blocked on the board's write lock past the bound outlives the release.
The board's own write lock still serializes it against a new server's writes, so the doc fix suffices.

### [LOW] A disk failure after the save still reports a saved write as failed

**Location:** `internal/boardengine/board.go:265`

**Issue:** The diff takes the record's first option, rendering before the save, for the in-memory render and the path guard.
The file writes still follow the save and still return an error through `rolledBack`.

## Focus verdicts

- Slug paths: every create path (`NewTask` via upsert, batch and merge; `ApplyPatch` slug change; `Store.Rename`; replay `addEntry`) meets the file-name rule; promotion keeps the slug.
  Refusing any `..` substring matches the record's no-`..` wording, which is not a defect.
- `checkRenders` uses `Render`, which differs from `RenderToDisk` only in discussed flags and beam modes, neither of which changes a file name, so the two agree; the doc contradiction is F5.
- Bug 2's residue is F7.
- Replay removal: see F2, F3 and F4.
  The inline strip of `order` goes beyond `Store.removeEntry`, which strips only `depends_on` and `ahead_of`, but it matches the record's statement that a removal leaves no such references, so it is not raised.
- `ShutdownBound` and `ReadBound`: both constructors set them.
  `ReadTimeout` expiry does cancel a running handler's context via net/http's background read, so the PollBound relation is real; nothing enforces it, but the internal caller is trusted, so it is not raised.
- Exit order: `Release` runs after Shutdown or Close on every path, and `errors.Join` keeps `ErrRunning` and the nil clean exit.
- `applyWrite`'s 200 for a project is inside the record's "or the entry is not in the view", and `board.html` guards a missing entry.
- Tests: each new test or row fails without its fix; the changed lifecycle assertion follows the new order, and no assertion was loosened.
- Commit messages match their diffs, and each carries a `Root-Cause:` trailer naming the defect.

## Rejected

- Correctness NIT on `checkRenders`' way forward for a create of a slug such as `c:x`: the default `design_prefix` is `design-` (`internal/boardengine/template.yaml:2`), so a rendered design path never has `:` as its second byte and PathGuard's drive-letter test cannot fire there; with no prefix shown reachable, the case is hypothetical.

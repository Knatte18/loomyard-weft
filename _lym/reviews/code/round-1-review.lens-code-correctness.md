```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness review of the diff. I traced each new or changed function through concrete inputs, including failure paths.

**Each function or branch, the case I ran, and the result**
- `readHaltStamp` (held.go): ran a line ending `; class: budget-escalation; settle: orch; halts_at_row: 1; halt: Code-Review@3; autonomy: full`. It reads class, settle and halt, and skips the autonomy field. A line with no `; class: ` returns false. **Correct.**
- `holdHeldRound`, `settle: operator` branch: at full the run is held with nothing posted. At halts, Decide returns none and nothing is held. **Correct.**
- `holdHeldRound`, escalation branch with `HeldRound` erroring: logs, returns false, and the item goes out unchanged. **Correct.**
- `holdHeldRound`, `Hold` failing, or a crash between `updateRecord` and `Hold`: the halt is already in `Held`. A retried item returns true at held.go:110-111, so it is never held and the held line is never sent. **Wrong** (finding 1).
- `holdHeldRound`, Slack post failing: logged and never retried. **Wrong** (finding 1).
- `pruneHeld`: tried a nil `Runs`, an unknown listing, and a listing without the slug. Only the last drops the key. **Correct.**
- `dispatch` with `held=true` on a question with ID 7: the question is settled unanswered and sent on as a post with the info frame. **Correct.**
- `instructionOf` with `VerdictLym`: picks the orch frame. **Correct.**
- `planReleases` on a draft with a module label shared with a running task: the depends_on edge is added. **Correct.**
- `planReleases` with a type label shared alone: no edge. **Correct.**
- `planReleases` with a parked draft: skipped. **Correct.**
- `planReleases` with a project whose member reads halts: the project waits. **Correct.**
- `reaches` with a running task O whose depends_on is project P, and P holding draft member D that shares O's label: `reaches(O, D)` follows O to P, then P's own depends_on (empty). It returns false, so D gets the edge D→O. The board's check goes O→P→D→O and refuses the write. **Wrong** (finding 2).
- `release` when a depends_on is added to the draft between `ListTasksFull` and `SetDeps`: `SetDeps` replaces the list with the plan's copy, which predates that edge, so the edge is lost. **Wrong** (finding 3).
- `release` when unit A is dropped (no longer draft, or refused) and a later unit B shares a label with A: `releasedAhead[A]` was set while planning. B still gets depends_on A and is released, waiting on a task that stays draft or parked. **Wrong** (finding 4).
- `release` when a draft is parked between the read and the write: the re-read checks only the draft status. `SetDeps` succeeds with the why `released <slug>: …`, then the release is refused and dropped. **Inconsistent** (finding 5).
- `dropRelease` with the same error twice: recorded once. **Correct.**
- `releasedLine` with no deps changed: `released <slug>: a draft task`. **Correct.**
- `heldRoundReading` when the status does not read: returns the error, and the round is not held. **Correct.**
- `heldRoundReading` when `EscalationFacts` errors: the facts become `{Unreadable: err}` with Round 0, so the round is held with a note reading "review round 0 was escalated over an input that could not be read". **Wrong** (finding 6).
- `sweepStep` when the start fails: nothing is recorded and the next tick retries. **Correct.**
- `sweepStep` when an agent is in flight: returns. **Correct.**
- `sweepCandidates` on a decision-titled note, a parked note, and a covered note younger than the wait: all excluded. **Correct.**
- `markTriageListed` on a sweep agent: the whole listing goes into Swept, whatever each note's outcome. A note reported `waits`, left out because it was parked when read, or refused because it carries depends_on stays a note and is never listed again. **Wrong** (finding 7).
- `triageHandOnLine` on a sweep agent: renders the sweep line over notes still listed. **Correct.**
- `tidyRemovesNotes` with a nil Level seam: reads as unread, so the off column applies and it returns false. **Correct.**
- `judgeTriageCreate` with recipe motif: passes. With recipe raddle: refused. **Correct.**
- `RoundHeld`, all branches: decision set, not held at halts, unread input, budget with continue not spent or granted here, nothing open. **Correct.**
- `HoldRun`: same pause request as `lym tender pause --hold`, with owner and record intents. **Correct.**

**Findings**

1. **MEDIUM, design**, `internal/autonomyengine/held.go:110-155`: a hold or held line that fails is never retried, so a halt can end up neither held nor reported.
   - The halt key is written to `Held` before `Hold`, and a later item of that halt returns true at line 111 without holding or posting.
   - A `Hold` error of any kind is only logged, not just the ownership refusal D10 names.
   - A failed Slack post is dropped.
   - A crash after `updateRecord` loses both the hold and the held line.
   - In every case `dispatch` (module.go, `covered && !held`) sends the orch the info frame. The new role-autonomy text tells it to "take no step on it, and post no held line of your own" (role-autonomy.md diff lines 117-118). Nobody holds the run and the operator is never told.
   - Evidence: held.go:110-155, module.go dispatch, contracts/orchrole/role-autonomy.md:114-121.

2. **MEDIUM, design**, `internal/autonomyengine/release.go` `reaches`/`planReleases`: the cycle drop does not follow a project to its members.
   - The board's cycle check does: `Dependencies.waitsOn` returns a project's members (boardengine/dependency.go:70-75; layer.go:72 DFS).
   - So a candidate O that waits on project P, where P holds the draft D, is not dropped. The depends_on write D→O is then refused every tick, and the refusal is recorded only once.
   - That breaks D8's "drops a candidate that waits on the task directly or through other tasks". It also falsifies the summary's "the board's cycle check never refuses the write".
   - Evidence: diff 005 release.go `reaches`; dependency.go:70-75; layer.go:66-75.

3. **MEDIUM, design**, `internal/autonomyengine/release.go` `release`: a depends_on edge added during the tick is lost.
   - `SetDeps` replaces the task's depends_on (board.go:427-429) with `unit.Deps`, which was built from the tick's first `ListTasksFull` reading.
   - The re-read with `GetTask` checks only the status, so an edge another writer adds between the two is silently dropped.
   - A dropped edge lets two tasks that touch one package run at once.
   - Evidence: release.go `release` (diff 005 lines 612-631); board.go:427-433.

4. **MEDIUM, design**, `internal/autonomyengine/release.go` `planReleases`: later releases can wait on a task that never got released.
   - `releasedAhead` is set for every planned unit before any write happens.
   - When an earlier unit's release is dropped (re-read no longer draft, parked, or refused), later units still get depends_on naming it and are released.
   - They then wait on a draft or parked task. D8 asks for edges only to tasks "this pass releases ahead of it".
   - Evidence: release.go lines 533-555 (plan) and 612-635 (writes per unit, early returns).

5. **LOW, design**, `internal/autonomyengine/release.go` `release`: a refused release leaves a write saying the task was released.
   - The re-read does not check the park, so a draft parked between read and write gets its depends_on written with the why `released <slug>: …`.
   - The release is then refused and dropped. The draft keeps the added edges, and the board's event says it was released.
   - Evidence: release.go lines 615, 620-634.

6. **LOW, design**, `internal/beamcli/dobbyautonomy.go` `heldRoundReading`: the module's own read error is treated as an unread input.
   - An `EscalationFacts` read error becomes `EscalationFacts{Unreadable: err.Error()}` with Round 0, so the run is held over the module's own (possibly transient) read failure.
   - The hold note and the Slack line misstate it as "review round 0 was escalated over an input that could not be read".
   - Evidence: dobbyautonomy.go heldRoundReading (diff 006 lines 57-62); heldround.go:46-48.

7. **MEDIUM, design**, `internal/dobbyengine/triageagent.go` `markTriageListed` (sweep branch): a swept note that did not become a task is never swept again.
   - Every listed note goes into `Triage.Swept` once the agent settles or hands on, whatever its outcome. `sweepCandidates` never lists a swept note again.
   - Three kinds of note stay notes for good with no one told:
     - a note the agent reports `waits`, which includes a note carrying depends_on, since the guard refuses its promote;
     - a note it left out because it was parked when read and is later unparked;
     - a non-covered note whose `triage_skip` the orch later clears.
   - The diff also removed role-triage.md's line saying such a note returns through the Releasing notes sweep.
   - Evidence: triageagent.go markTriageListed (diff 008 lines 439-447); triage.go sweepCandidates (`slices.Contains(swept, note.Slug)`); role-triage.md diff lines 182-183.

No throwaway repositories created.

Tool calls:
1. Read boardengine `Dependencies.waitsOn` and grepped store.go for park handling, to confirm the board's cycle check follows a project to its members; the manifest held layer.go's DFS but not `waitsOn`.

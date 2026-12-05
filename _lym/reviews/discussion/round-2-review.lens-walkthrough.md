```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked the end state against what the decision says it is for.

**Walkthrough list**

- **D1, held.** Case: a run at `full` lands under a dobby at `full`. The landing hub event is appended with `delivery: batched`, the owed line is cleared, and the flush reports the event once.
- **D1, broken.** Case: a task whose `run_settings` set `beam.autonomy: full`, under a parent worktree at `halts`. The event is stamped `batched`, but only a dobby whose own level is `full` holds a flush, so the event is never reported. Finding W1.
- **D1, broken.** Case: the dobby restarts after the landing append succeeded but before the owed line was cleared. The next tick appends the landing again under a new id, and the flush reports it twice. Finding W2.
- **D2, held.** Case: `stopclass.Decide(orch-wake, full)` answers `setting`, and the site reads the list for its class.
- **D3, broken.** Case: a cause-`decision` escalation below the hard cap, which the arbiter rules "accept the gap". It files the note and runs `circling continue` with no `--in-scope`. A continue runs another round; it does not close the segment. The next round's reviewer cannot see the ruling, so it raises the same finding again. Finding W3.
- **D4, held** for a design-class BLOCKING finding: grant, arbiter continue, granted round, then `operator-step` at the raised cap. **Broken** for a decision-class BLOCKING finding ruled "accept the gap": the granted round re-raises it the same way as in D3 (folded into W3).
- **D5, held** at Finalize. Case: a budget-only halt. The kind is persisted, the `landing-rerun` row answers `lym`, the run is resumed once, and a second halt is handed back.
- **D5, broken** at Parent-Align. Case: a budget-only halt there. `HandsBack` admits Parent-Align, but D5's bound is "once per Finalize visit" and D5 says the re-run happens "under the parent lock", which Parent-Align never holds. Finding W4.
- **D6, held.** Case: `farm-dotnet-warm-tree`. The tackler hands back with a recommended option first.
- **D7, held.** This is stencil text only.
- **D8 digest, held.** Case: one landing woke the orch at `halts` and one was batched at `full`; `delivery` gives one wake and one batched line.
- **D8 convergence, broken.** Case: a finished, archived run. Its worktree is gone, so `beam.halt_chase_min` cannot be read "in the run's own worktree". The timing report also has no settler value for the orch. Finding W5.
- **D9:** not walked. A parent decision (an "Added after Discussion" entry) took it out of scope, so the handler covers it.

**Findings**

**W1: MEDIUM, design. `_lym/discussion/decision-record.md:47-49` and `:61` (D1)**
- **Summary:** An event batched for a run at `full` under a dobby that is not at `full` is never reported.
- **Mechanism:**
  - The site asks the `orch-wake` row at the run's level, which can be `full` through `run_settings`.
  - The flush exists only in "the dobby of a worktree whose level is `full`".
  - A run at `full` under a parent at `halts` stamps `batched`, clears its owed line, and no flush ever lists it.
- **Evidence:**
  - `internal/stopclass/actions.go:216-219`: `set-autonomy` covers "a worktree's beam.yaml or a task's `run_settings`".
  - `decision-record.md:61`.
- **Fix:** Pick one level for both sides. Either the site asks `orch-wake` at the dobby's own resolved level, or every dobby holds a flush that lists every `batched` event of its scope, whatever its own level.

**W2: MEDIUM, design. `_lym/discussion/decision-record.md:56-58` (D1)**
- **Summary:** A dobby restart between the batched landing's append and the clearing of its owed line appends the event again under a new id, and the flush reports it twice.
- **Mechanism:** The append and the state write are two steps. The owed line in `LandNoticeState.Line` outlives a restart.
- **Evidence:** `internal/dobbyengine/landnotice.go:165-196`, where the line stays owed until `dropLandNotice`.
- **Fix:** Clear the owed line before the append and re-append only if the clear rolls back, or key the event's id on the run and its landing commit so the flush's mark deduplicates it. Otherwise, state the double report as the bound.

**W3: MEDIUM, design. `_lym/discussion/decision-record.md:118-123` (D3) and `:144-145` (D4)**
- **Summary:** A ruling that leaves no fixer work is closed with `circling continue`, which runs another review round and does not close the segment.
- **Mechanism:**
  - Code review reads neither `Decision for` notes nor a continue's why.
  - The next round therefore raises the same decision finding again and escalates again.
  - The arbiter rules again, under a new note slug per round, until the hard cap.
  - At the cap, accept is `held` while the finding is BLOCKING, so the stop is handed on, or after a grant it becomes a severe halt.
- **Evidence:**
  - `grep "Decision for" contracts/stencils` matches only discussion and darn stencils.
  - `contracts/stencils/loom/loom-rubric-code-review.md` names no circling ruling.
- **Fix:** Close a no-fixer-work ruling with `circling accept`. Where `accept-held` stops that (a BLOCKING decision finding), state that the ruling must reach the next round's reviewer, for example by the review stencil reading the run's `Decision for` notes or the circling why, and add that to D3's Review acceptance bullet.

**W4: MEDIUM, consistency. `_lym/discussion/decision-record.md:162-189` (D5)**
- **Summary:** D5 sets the kind at every halt `HandsBack` admits, which includes Parent-Align, but D5's re-run is "under the parent lock" and its bound is "once per Finalize visit". Neither applies to Parent-Align, which takes no parent lock.
- **Evidence:**
  - `internal/landingshed/handback.go:13-18`.
  - `internal/landingshed/doc.go:31`: Parent-Align takes no parent lock.
- **Fix:** Either limit the `landing-rerun` row to Finalize halts, with Parent-Align's transient halts handed back as today, or name Parent-Align's bound as once per Parent-Align visit and drop "under the parent lock" for it.

**W5: MEDIUM, design. `_lym/discussion/decision-record.md:212-213` (D8)**
- **Summary:** Convergence reads finished runs from the prime, and their worktrees no longer exist, so `beam.halt_chase_min` cannot be "read in the run's own worktree".
- **Second gap:** The timing report credits stops to judge, shed, tackler, arbiter, alignment, unknown, open or a caller label. Nothing pins that the orch's resume shows up as an orch settle.
- **Evidence:**
  - `internal/reportcli/cli.go:87-110`: "reads the hub's finished runs … runs from the hub's prime worktree only".
  - `internal/reportengine/timingstops.go:28-37` and `:331-360`.
- **Fix:** Read `beam.halt_chase_min` from the run's parent worktree as it stands at report time, or from a value recorded with the run. State which caller label marks an orch settle, verified in `shedengine` history labels, or name it as new.

Tool calls:
1. `git log` and `git diff` on the decision record, to find its changed hunks (the record is not in this branch's log), plus a grep for `Decision for` across `contracts/stencils`, to see whether any reviewer reads arbiter notes. My context lacked both.
2. A listing of `contracts/stencils/loom` and a grep of `loom-rubric-code-review.md` for circling or in-scope rulings, to confirm the code reviewer never sees a ruling. My context lacked both.

I created no throwaway repositories.

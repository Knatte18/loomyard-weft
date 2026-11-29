```yaml
lens: interactions
outcome: reported
```

Task: run the interactions lens over the decision record's pairs of decisions.

**Pairs checked**
- D2 × D3 (Ahead-Check writes the record and verdict, Ahead-Await reads them): held.
- D2 × D9 × D8 (Ahead-Check sets `ahead_of` on a `wait` verdict too, so C is held): held.
- D2 yield × D6 park mark (the driver re-calls a yielding row, and the row commits a park mark before each yield): broken (F3).
- D2 goto-to-Ahead-Check × D5/D6 (the plan-ahead record and park mark a goto leaves behind): broken (F1).
- D3 × D5 step 1 (on a `wait` path the record is marked merged, so Dependency-Await passes): held.
- D3 × D4 (after D3 the record is marked merged, so the exemption is off for the whole Plan): held.
- D3 × D6 resume text (the resume "goes on at D5's step 3" also for a run parked at Ahead-Await): broken, wording (F5).
- D4 exemption × D5 step 5 ("off for this run only" while the record is not yet marked merged): held, by explicit override.
- D4 × D5 step 8 amend path (the ring's gate runs after step 7 marked the record merged): held.
- D5 steps 3–7 × D7 on crash and re-entry (merge, drift capture, gate, fixer and recorded entries again): broken (F2).
- D5 step 6 over-cap Stuck × D7 way forward "record the calls by hand": broken (F4).
- D5 step 8 Stuck "findings, no amending entry" × goto Plan-Write or Plan-Burler-Review (record already merged, Done clears the mark): held.
- D5 step 8 amend route × D8/D9 (the mark stays through the ring, cleared at step 1 on re-entry): held.
- D6 × D1 (a parked run is resumed before new starts under one `beam.max_runs` count; the waiting list shows it as running): held.
- D6 Parked × D5 step 3 (the row clears the park mark; a crash after the clear and before the merge reads as running with no driver, and gets a pass): held.
- D6 bound "the parent can still move the run by goto or cancel" × D5/D2 clear points: broken (F1).
- D7 × D5 step 8 (an entry that names no card carries no amends-plan flag, so the run goes Stuck or Done with no ring): held, by design.
- D9 clear paths × D5/D3 clear steps (cancel, discard, landing, D3, D5; a goto is not a clear path): held for `ahead_of`, since Dependency-Await's Done clears it later.
- Constraint PATTERN-refusal-way-forward × D2/D5/D7 Stucks: broken (F6).
- Acceptance criteria × D2/D5/D6: the goto, re-entry and crash paths are missing (folded into F1 and F2).

**Findings**

F1 — BLOCKING, design. Location: `_lym/discussion/decision-record.md` D6 "Bound", D5 steps 2–3, D2 "Bound".
- **Problem:** a parked run that the parent moves by goto keeps its park mark, so it reads `Parked` forever.
- **How it happens:**
  - Only D5 step 3 clears the park mark, and it runs only once no recorded dependency is pending.
  - D6's bound offers "the parent can still move the run by goto". A goto from Dependency-Await (or Ahead-Await) to Plan-Write or Ahead-Check leaves the committed mark in `plan-ahead.yaml`.
  - `runfsm.Judge` then reads `Parked`, which ranks above running, and D6 makes pass planning and run notices skip it. So the run at its new row is never driven and never reported as a dead driver.
  - D6 resumes it only once Pending lists none of the recorded dependencies, so while A is unlanded it is stranded.
  - D2's goto back to Ahead-Check "writes no plan-ahead record" when every dependency has landed, and never says it removes an old record carrying a park mark or a merged mark.
- **No criterion covers it:** neither the D6 nor the D2 criteria cover a goto or cancel out of a parked row.
- **Evidence:** decision-record.md lines 121–122, 154–158, 165, 181, 74–76; `internal/runfsm/state.go` lines 67–103 (order and precedence); `internal/dobbyengine/passes.go` lines 151–157.
- **Fix:** state which paths clear the park mark (goto, `lym loom resume`, cancel, and Ahead-Check's rewrite, which drops or resets the record) and add a criterion for each.

F2 — BLOCKING, design. Location: decision-record.md D5 steps 3–7, D7.
- **Problem:** Dependency-Await's re-entry after a crash or halt between steps 3 and 7 is not idempotent.
- **How it happens:**
  - Step 3 clears the park mark first, but the merged mark is written only at step 7.
  - A re-entry with the record not marked merged and nothing pending therefore runs step 3 again (merge and parent catch-up), step 4 (a second drift capture, moving another baseline to backup), step 5, and step 6 (another fixer session).
  - D7 then records each proposed entry again through `lym loom decision add`, duplicating `### Added after Discussion` entries and amendment-record lines when the crash came after D7 recorded and before step 7.
- **No criterion covers it:** no step-level progress mark exists, and no acceptance criterion covers re-entry.
- **Evidence:** decision-record.md lines 121–134, 203–206; `internal/loomcli/decision.go` header (add is append-only, with no dedup).
- **Fix:** record step progress in the plan-ahead record (merged tip, entries recorded) so a re-entry skips the done steps, and add a re-entry criterion.

F3 — MEDIUM, design. Location: decision-record.md D6 "The park mark", D2 yield sentence.
- **Problem:** the record has the driver re-call any yielding row (D2), and D6 writes and commits a park mark "before a `DependencyAwait` row yields". Each re-call of a still-pending row therefore commits the mark again, until the dobby ends the processes.
- **Nothing states:**
  - that the write happens only when the mark is absent;
  - how the driver loop ends after the first park, since a yield persists nothing and nothing in shed stops the re-call loop;
  - the order between the committed mark and the dobby ending the driver.
- **Evidence:** decision-record.md lines 63–64, 154–155, 164; `internal/shedengine/doc.go` lines 20–21.
- **Fix:** state that the mark is written once, and that the yield on a parked row ends the pass (or the driver stops on the mark), with the order relative to the dobby's process end.

F4 — MEDIUM, design. Location: decision-record.md D7 over-cap way forward, D5 steps 3–6.
- **Problem:** after the over-cap Stuck at step 6, the record is not marked merged.
- **How it happens:** the stated way forward is to "record the calls by hand", then resume. The resumed row finds the record unmerged and nothing pending, so it re-runs steps 3–6. The fixer proposes against the same gate findings again, since the hand entries change no card, goes over the cap again and is Stuck again. That way forward never leaves the row able to pass.
- **Evidence:** decision-record.md lines 130–135, 205–206.
- **Fix:** have the over-cap path mark the merge done (step 7) before the Stuck, or let a resume after hand-recorded entries skip the fixer and route to `amendment_target`. Name that way forward in the criterion.

F5 — LOW, consistency. Location: decision-record.md D6 "How it resumes".
- **Problem:** "The row then finds no dependency pending and goes on at D5's step 3" is wrong for a run parked at Ahead-Await. That run goes on at D3's merge, with no drift re-capture, gate or fixer.
- **Evidence:** decision-record.md lines 87–89, 176.
- **Fix:** name D3's merge step for Ahead-Await.

F6 — MEDIUM, consistency. Location: decision-record.md Constraints, the PATTERN-refusal-way-forward bullet.
- **Problem:** the Constraint lists "an unreadable snapshot" as a new Stuck with a way forward, but no Decision introduces that Stuck.
  - D2 states only Done, `wait` and a yield on an unapproved snapshot.
  - D5's own Stucks (a merge failure through Parent-Align's fixer under its own row name, and the drift capture failure) are missing from the list.
- **Evidence:** decision-record.md lines 56–70, 256–257, 124–127.
- **Fix:** add the unreadable-snapshot Stuck and its way forward to D2, or drop it from the Constraint. List each Stuck the new rows can give.

Tool calls: none.

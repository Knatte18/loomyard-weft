## Interview

This session ran autonomously, so no operator turns took place.
Each question below was settled by an auto-pick, which the question ledger records.

### Turn 1 — exploration

- Board: the task sits under project `plan-ahead-chains`, whose part 1, the jacquard recipe, is built.
  No `Decision for pipelined-chain-planning:` note exists.
  The task's recipe is motif, so this record becomes the entry's Sketch.
  The body's last bullet, "Not for now", is read as the reason it runs motif only; the record's Open risks asks the parent to confirm.
- Code facts gathered by three exploration subagents and confirmed by reads:
  - the jacquard rows and the tapestry Jacquard block;
  - Parent-Align's merge, merge record and fixer modes;
  - the plan amendment record and `--amends-plan`;
  - dobby's readiness, pending and slot counting;
  - `runfsm` states, which hold no park state;
  - the board's At cell;
  - `lym loom peers`, which reads only worktrees on this machine;
  - the plan gate's `path-missing` and glyph resolve checks;
  - drift's baseline capture with backups.

### Turn 2 — design auto-picks

- The release rule is derived from board status and recipe rows (D1).
- The up-front estimate is an agent session (D2), and a wait verdict parks before Plan (D3).
- The snapshots are design context, with a plan gate exemption for what the snapshot creates (D4).
- One wait engine serves two rows, and the merge reuses Parent-Align's (D5).
- `Parked` is a `runfsm` state with no slot (D6).
- The fixer writes through `lym loom decision add` (D7).
- The chain bound reads the board mark (D8 and D9).
- A glossary line names the parked run (D10).

### Turn 3 — lens review

Each fork returned a report.
Findings are merged across lenses where they are the same; each line ends with what was done.

- walkthrough 1, bound-breaker 3 (BLOCKING): D1 never counted a tapestry dependency.
  Fixed: rows are read through block rows into the recipe a block runs.
- board-scope 1 (MEDIUM): D1's "after the approve row" counted the Plan-Burler rows.
  Fixed: the main line follows `on_done` edges from the approve row's `on_done`, never an `on_stuck` ring.
- walkthrough 2, bound-breaker 1, existing-paths 1 (BLOCKING): `Parked` could not be derived from a yield, which persists nothing, and dobby passes and notices would misread it.
  Fixed: D6 now has a committed park mark in the plan-ahead record, read by `ReadRun`, with `Parked` ahead of running, and passes and notices skip it.
- interactions 1 (BLOCKING): D4's exemption ended at the dependency's landing, before the merge.
  Fixed: it is keyed on the record not being marked merged.
- walkthrough 4, bound-breaker 2 (BLOCKING/MEDIUM): `plan:` handle spellings would not resolve after the merge.
  Fixed: B cites created symbols by plain glyph, matched against the snapshot's Create unit and member.
- interactions 2, walkthrough 3: on a wait verdict, Dependency-Await merged and re-aligned again.
  Fixed: D3 marks the record merged, and D5 step 1 passes on a merged record.
- interactions 3, walkthrough 5: the gate ran after the amendment was recorded but before it was carried.
  Fixed: the gate runs before the fixer, its findings are fixer input, and findings route through the ring when amended, or Stuck otherwise.
- interactions 4, bound-breaker 11: a dependency removed from the board never resumed B.
  Fixed: resume keys on Pending, and D7's cap catches the large re-align.
- interactions 5, bound-breaker 4, walkthrough 8: Ahead-Check's yield was unbounded when a dependency was sent back.
  Fixed: a dependency no longer counting as planned gives `wait`. A yield stays only for an owed push, re-called by the driver as any yield.
- interactions 6, existing-paths 3: the aligned tip was unstated.
  Fixed: D5 step 7 sets it to the merged tip.
- existing-paths 2: the merge reuse could share Parent-Align's fixer attempts.
  Fixed: D5 runs under its own row name.
- bound-breaker 5: a landing made on another machine was absent from the local parent.
  Fixed: D5 catches the parent up from origin through fabric before the merge.
- walkthrough 6: the fixer's diff was taken from a records tip.
  Fixed: it is now the merged range, with the dependency's landing commits named.
- walkthrough 7, bound-breaker 6: the cap counted entries after they were recorded.
  Fixed: the fixer proposes, Go counts the cards named and records only under the cap.
- board-scope 2, bound-breaker 7: the mark cleared before the re-aligned plan was approved.
  Fixed: it clears at Dependency-Await's Done, after re-approval.
- board-scope 3: D6's resume ignored a pause or hold, against the `dobby-pause-lift-resume` design.
  Fixed: resume skips a run a pause covers.
- existing-paths 4: `ahead_of` went stale on cancel, discard or takeover.
  Fixed: every run-status clear path clears it, and Ahead-Check rewrites it on re-entry.
- existing-paths 5: entry writers could drop the field. Fixed: D9 states every board writer carries it.
- existing-paths 6: the dobby's waiting list showed a running B as waiting. Fixed: D1 states it shows as running.
- existing-paths 7: the hub start, beam start and hibernate reopen paths could reopen a parked run. Fixed: D6 states they leave it closed.
- interactions 7: the board could not tell parked from planning. Fixed: D9 reads the status's `DependencyAwait` row.
- bound-breaker 8: fan-out of parked runs had no stated bound.
  Fixed: D6 states the bound, the dependents released, and adds no cap, per YAGNI.
- bound-breaker 9: "`NoSlot` is the one exemption" was wrong. Fixed in Constraints.
- bound-breaker 10: "exactly as a later start" was overstated. Fixed: D3 now says what differs.
- board-scope 4, leanness 9: the "Not for now" bullet was a question for the parent. Fixed: it is now in Open risks.
- leanness 1, 2: D1 and D2 rationale argued against rejected alternatives. Fixed: both are cut.
- leanness 3: the duplicate open risk duplicated D1's bound. Fixed: dropped.
- leanness 4: the auto-mode assumptions restated the decisions. Fixed: they are now one-line pointers.
- leanness 5: the duplicated facts. Fixed: the plan-spec fact moved into D4, and the peers fact dropped, since D2 binds the read path.
- leanness 6: the PATTERN lines restated the decisions' bounds. Fixed: the owner-machine and dobby-runs lines are cut.
- leanness 7: the in-scope list mirrored the decisions. Fixed: it now reads "D1 to D10".
- leanness 8: the D4 criterion's tier was open. Fixed: tier1, since the glyph resolve pass runs.

## Rejected alternatives

- A second dependency field for "may plan after": the operator ruled one list.
- Plan and build as two recipes sharing one standing pair: the operator dropped this, because it leaves a pair on disk with no run.
- A Go overlap count for the up-front estimate, matching the paths A's cards touch against B's citations.
  A chain's parts overlap by design, so the count would refuse the case the task exists for.
- Dobby making the estimate before release: dobby spawns no agent sessions, and the estimate needs one.
- On a wait verdict, returning B to the ready queue: B has already started, and cancelling it would discard its pair.
- Reading A's record and plan through `lym loom peers`: it fails when A runs on another machine.
- The re-align fixer editing cards directly: that bypasses Plan-Review's re-check of an approved plan.
- The fixer running `lym loom decision add` itself: Go could then check the cap only after the entries were recorded.
- Reading "past plan approval" from A's `approved: true` flag: dobby would have to read another run's files, while the board status is on every machine.
- Keeping the drift baseline at B's fork point: drift would then count A's change as B's.
- Deriving `Parked` from the row's yield alone: a yield persists nothing.
- Citing A's created symbols by A's `plan:` handle: handles are plan-local and do not resolve after the merge.
- A cap on parked runs per machine: nothing asked for one, and each parked run took a run place when it started.
- A hub default of off for `beam.plan_ahead`: the operator described plan-ahead as the behaviour of a chain.

## Review rounds

_No rounds yet._

## Question ledger

- Q1: may a discussed tapestry entry plan ahead? Auto-pick: yes, since it runs jacquard's rows from a stored record (D1).
- Q2: how is "A's plan approved" read? Auto-pick: A's board status producer on the main line after the approve row, read through block rows (D1).
- Q3: who estimates how much of A will change? Auto-pick: an agent session in the Ahead-Check row (D2).
- Q4: where does B wait on a `wait` verdict? Auto-pick: parked at Ahead-Await, before Plan (D3).
- Q5: how do B's cards cite what A creates? Auto-pick: by plain glyph, with a plan gate exemption until the record is marked merged (D4).
- Q6: how does the drift baseline survive the merge? Auto-pick: it is re-captured on the merged tree (D5).
- Q7: how is a park expressed? Auto-pick: a committed park mark read into a `runfsm` state `Parked` (D6).
- Q8: how does the fixer change B's design? Auto-pick: it proposes, and Go records under a card-count cap, routing through the Plan-Review ring (D7).
- Q9: how is "one parked run per chain" enforced? Auto-pick: a dependency carrying `ahead_of` does not count as planned, cleared only after re-approval (D8).
- Q10: is `beam.plan_ahead` on by default? Auto-pick: yes.
- Q11: does "Not for now" in the entry's Bounds cut anything? Open: recorded under Open risks for the parent.

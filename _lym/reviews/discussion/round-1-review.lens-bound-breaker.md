```yaml
lens: bound-breaker
outcome: reported
```

Task: as the bound-breaker fork, attack every bound, guard and code claim in the decision record and report the ones that break.

**Claims attacked**
- D1, "status read is the latest transition; a send-back after Ahead-Check does not stop B": held.
- D1, "counts as planned" from a main-line producer: **broken**. A goto past Plan-Bouncer puts A on the main line with no `approved: true`, so D2 yields with nothing to end it (F3).
- D1, the Plan-Burler rows are excluded through `on_stuck`: held.
- D2, "the driver re-calls it as it re-calls any yielding row": **broken** (F3).
- D2 bound, "a goto back to Ahead-Check takes a fresh snapshot and rewrites the mark": **broken** (F8).
- D3 bound, "plans from the landed code; later rows read the merged tip": **broken** (F1, F6).
- D4 bound, "the exemption covers only refs a snapshot creates and ends when the record is marked merged": **broken** on the D7 over-cap path (F2). Held on the other paths: a rename or delete in A's plan is caught by step 5's gate.
- D5 step 3, catch-up and merge under its own row name: held.
- D5 step 4, re-capture "through driftengine's main capture": **broken** (F1).
- D5 steps 3 to 7 on a crash and re-entry: **broken** (F4).
- D5 step 8, "routes the run to `amendment_target`": **broken**. No producer outcome routes, and the reroute edge has no cap (F7).
- D5 step 8, the Stuck with way forward "goto Plan-Burler-Review": held. The ring's plan gate runs with the exemption off.
- D6, "`Parked` takes precedence over running; every reader takes it from `runfsm.Judge`": **broken** (F5).
- D6, "a dependency that leaves the board counts as met": held (`dependency.go:54-55`).
- D6, resume keys on the recorded dependencies: **broken** when `depends_on` grows after Ahead-Check (F9).
- D6 bound, "parked runs are bounded by the dependents released": **broken** (F10).
- D6, "only the owner machine's dobby resumes": held.
- D7 bound, "one broad entry cannot pass a large change under the cap": **broken** (F11).
- D7, "Go records through `lym loom decision add`'s writer": **broken** on its `--by` label (F12).
- D7 bound, "nothing over the cap is recorded before a human looks": held. But the stated ways forward leave the row stuck (F2).
- D8, one parked run per chain, under a fan-in, a start/mark race and two dobbys: held. A fan-out gives two parked runs under one dependency, which reads as allowed.
- D9, every run-status clear path clears `ahead_of`: held as stated.
- Constraint, "Yield persists nothing": held (`shedengine/doc.go:20-21`).
- Constraint, "Pending counts an absent slug as met": held.
- Constraint, "a main capture moves the baseline to a backup": held.
- Constraint, "the run view's `NoSlot`, `OwnedElsewhere` and `EntryEnded` are the exemptions": **broken** in detail (F13).

**Findings**

F1 — BLOCKING, design. Location: decision-record.md D5 step 4, and D3's "goes on to Drift-Baseline".
- D5 step 4 re-captures the drift baseline through the main capture at Dependency-Await. The main capture is refused there.
- Evidence: `internal/driftengine/checkmain.go:31-33` admits a main capture only at Drift-Baseline or at a Drift-Await halt. `checkmain.go:37` refuses whenever HEAD is not the branch point.
- The branch point is `pairMergeBase` (`internal/loomcli/driftwiring.go:137`). After a non-fast-forward merge of the parent, HEAD is the merge commit, not the merge base.
- D3's Drift-Baseline meets the same HEAD check after Ahead-Await's merge.
- The record does not say whether the merge fast-forwards, and it names no change to the precondition.

F2 — BLOCKING, design. Location: D7's over-cap Stuck, and D5 steps 6 and 7.
- The over-cap Stuck comes at step 6, before step 7 marks the record merged. Neither stated way forward lets the row pass.
- Recording the calls by hand: the resume re-enters at step 3, re-runs the fixer, and goes over the cap again.
- A goto to Plan-Write: Plan-Write runs with D4's exemption still on, over the merged tree, so it can be approved against the snapshot. Dependency-Await then re-runs steps 3 to 6 and may stop again.
- Evidence: the D5 step order in decision-record.md, and D4's "exemption holds while … not marked merged".

F3 — MEDIUM, design. Location: D2, the yield on an owed push.
- "The driver re-calls it as it re-calls any yielding row" is false.
- Evidence: `internal/sheddriver/drive.go:335-337` and `internal/sheddriver/doc.go:19`. A yield ends the driver with `ExitYield`, and only the dobby's next pass re-calls the row.
- Nothing bounds the yield. Counterexample: A reaches Webster by `lym loom goto` past Plan-Bouncer, so its plan never gets `approved: true` while A's status counts as planned. B yields on every pass, holding its slot and session.
- A records push refused for good on A's side gives the same endless yield.

F4 — MEDIUM, design. Location: D5 steps 3 to 7, crash and re-entry.
- Step 3 clears the park mark before the merge, and step 7 marks the record merged only after D7 has recorded its entries.
- Counterexample: a crash after D7's `decision add` writes and before step 7. On re-entry no dependency is pending, so steps 3 to 6 run again.
- The result is a second capture with another backup, a second fixer session, and a second set of Added-after-Discussion entries and amendment lines.
- The record states no idempotence marker.

F5 — MEDIUM, design. Location: D6, the `Parked` state.
- The record places `Parked` only above Running. Its place against Paused, Halted, Cancelling and Landing is unstated, and so is its `Act` answer.
- Evidence: `internal/runfsm/state.go:67-103` and `act.go:112-140`. A new state falls to the default `AnswerAct`.
- Counterexample: a hand `lym batten run` or `lym loom resume` acts on a parked run and reopens a session the dobby closed. The record names no trigger that closes it again.
- Second counterexample: if `Parked` sits above Cancelling, a cancel of a parked run reads `Parked`.

F6 — MEDIUM, design. Location: D3 bound, "its merge record names the merged tip, so later rows read that tip".
- D3 reuses only D5's merge step. Only D5 step 7 sets the aligned tip.
- Evidence: `internal/landingshed/fixer.go:55-56` and `parentalign.go:338-339`. With no aligned tip, Parent-Align reads the parent's changes from the fork point.
- So a later Parent-Align after a D3 wait re-reads A's whole landing as brought in.

F7 — MEDIUM, design. Location: D5 step 8, "routes the run to the recipe's `amendment_target`".
- A producer has no outcome that routes to a named row. The only routing edge from a row's own call is `on_reroute`, which spends Shed's reroute cap (`jacquard-recipe.yaml:45-48`).
- The record names neither the edge nor its cap, nor whether it shares Webster's reroute budget. The edge is unbounded in the record.

F8 — MEDIUM, design. Location: D2 bound, "a goto back to Ahead-Check takes a fresh snapshot … rewrites the mark".
- Counterexample: the parent sends the run back to Ahead-Check after Webster has committed code.
- D5 step 4's premise, "B holds no code change yet", is then false, and the baseline captures B's own change.
- With every dependency landed by then, D2 "writes no plan-ahead record". It does not say it removes the old record or clears `ahead_of`. A stale unmerged record keeps D4's exemption on and sends D5 through its merge again.

F9 — MEDIUM, scope. Location: D6 resume, and Scope's "B builds only after each dependency has landed".
- Resume keys on the recorded dependencies only. A dependency added to B's `depends_on` after Ahead-Check is never waited on.
- So B builds before it lands, against the Scope bullet.

F10 — LOW, design. Location: D6 bound, "the number of parked runs is bounded only by the dependents released, since each one took a run place".
- The run place is given back at park, so the dobby starts more tasks. Parked pairs pile up past `beam.max_runs` with no ceiling, and each keeps its pair and baseline on disk.
- The stated bound is no bound.

F11 — MEDIUM, design. Location: D7's cap and D5 step 8.
- An entry that names no card counts as one card, gets no amends-plan flag, and so triggers no route through the Plan-Review ring.
- Counterexample: the fixer proposes one card-less entry such as "re-plan the store layer". It is recorded under the cap. With a clean gate the row is Done, and the plan never carries the entry.
- "Every gate finding is covered" is a claim the fixer makes, and Go checks it nowhere.

F12 — MEDIUM, design. Location: D7, "Go records each entry through `lym loom decision add`'s writer".
- The writer takes only the `--by` labels `parent`, `operator` and `arbiter`. The caller check admits only the operator's unnamed shell, the run's arbiter or an orch on the chain.
- Evidence: `internal/loomcli/decision.go:1026` and `decision.go:804-846`.
- Go recording from the run's own row must take a label it is not, misattributing a fixer's proposal to the parent or operator. The record names no label.

F13 — NIT, consistency. Location: Constraints, the fact on `internal/dobbyengine/passes.go`.
- The owned-elsewhere slot exemption is read from the dobby state record, `record.Runs[slug].OwnedElsewhere`, not from the run view.
- Evidence: `internal/dobbyengine/starts.go:323-329`.

**Tool calls**
1. A grep of the fabric merge verb, the sheddriver yield handling and the decision caller check. The manifest held none of the yield re-call path or the `--by` admission.
2. A read of `decision.go:800-847` and a grep of the Yield lines in sheddriver and shedverbs, to confirm the caller refusal and that a yield ends the driver.

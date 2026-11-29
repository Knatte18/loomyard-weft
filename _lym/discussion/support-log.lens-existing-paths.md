```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: I traced the code paths that already run and that meet the state each decision adds or changes, and checked whether each decision's result survives them.

**Findings**

1. **BLOCKING, D6 (Parked state):** a parked run still reads as an ordinary running run on every existing path, because a yield persists nothing.
   - Evidence: `internal/shedengine/shed.go` says RunYielded "has no State twin … it stays at the same row, still running", and `shedengine/doc.go` says "Shed persists nothing".
   - So `runfsm` cannot tell "yielded at DependencyAwait on an unlanded dependency" from "running at DependencyAwait while the merge or fixer works". D6 derives `Parked` from "a row that has yielded", which no record holds.
   - Two dobby readers then misread it:
     - `dobbyengine/passes.go` `drivable` and `planPass` give every batten-running run a full pass on each probe tick. The parked run gets re-driven, which reopens what D6 closed.
     - `dobbyengine/runnotice.go` judges "a dead driver … once the child has been running for driverStartGrace". It names a respawn and `lym loom start` for a run whose driver D6 deliberately ended.
   - Fix: persist a park mark that `pairteardown.ReadRun` reads, make `Parked` take precedence over running in `runfsm`, and state that `planPass` and the run notices skip a run judged `Parked`.

2. **MEDIUM, D5 (merge reuse):** reusing Parent-Align's merge risks sharing its fixer attempts and failure record.
   - Evidence: `parentalign.go` keys both by `parentAlignName` (`FixerAttemptsPath(m.deps.RecordsDir, parentAlignName)`), and the failure record carries the row name.
   - If Dependency-Await reuses the code under that name, its fixer spends Parent-Align's attempts and halt marks before Parent-Align ever runs.
   - Fix: state that Dependency-Await keeps its own attempts and failure record under its own row name.

3. **LOW, D5 (aligned tip):** the record does not say what aligned tip Dependency-Await writes.
   - Parent-Align's `align` reads `earlier.AlignedTip` and otherwise falls back to `rec.AlignFrom`, which is the post-merge base, so a later Parent-Align judges only new commits either way.
   - Stating that the merged tip becomes the aligned tip pins that behaviour.

4. **MEDIUM, D9 and D8 (`ahead_of`):** no path clears the mark when B's run ends any way other than its merge step.
   - A cancel, a discard, a takeover that re-runs from origin, or a goto back past Ahead-Check leaves `ahead_of` set.
   - The board then shows `plans ahead of <slug>` on an entry with no run, and D8 keeps C from ever counting B as planned.
   - Fix: say which existing reset paths (cancel/discard via pairteardown, the board status clear) also clear `ahead_of`, or derive the mark from the live run.

5. **LOW, D9:** I could not confirm whether an orch's `lym board upsert`, or another writer that rewrites the whole entry, keeps an unknown or new field like `ahead_of`. If one replaces the entry from its own struct, the mark is lost mid-run. Worth stating that every entry writer carries the field.

6. **LOW, D1:** `boardengine.Dependencies.Pending` also feeds `battencli/dobbyreads.go` `TaskView.PendingDependencies` and the dobby view's waiting list. A running B planning ahead would still be listed as waiting on A. The record keeps Pending unchanged but does not say how that view treats a running entry.

7. **LOW, D6 (paused hub):** a hub pause, `lym beam stop --all` followed by a start, or a hibernate wake each go through their own reopen paths, and I did not trace them. The record does not say that they leave a parked run's session closed, or how a pause and a park combine in `runfsm` precedence.

**Paths traced, per decision**

- D1:
  - dobby start pass `heldByEntry` reading Pending: survives, since the new check sits beside it.
  - dobby view waiting list reading Pending: misreads (finding 6).
  - board status `<state> · <producer>` as the source: survives.
- D2:
  - Record-Seed re-run: survives, since it writes nothing over an existing record.
  - snapshot under `_lym/loom/ahead/`: no other writer.
- D3: shares D6's breakage (finding 1).
- D4:
  - plan gate at Plan-Write, the Plan-Burler-Fix gate and `validate-plan`: survives if the exemption keys on the plan-ahead record, as stated.
  - Webster's begin plan-conflict check: survives, since it runs after the merge.
- D5:
  - Parent-Align's `readMergeBefore` and `align`: survive; the aligned tip is unstated (finding 3).
  - Parent-Align's fixer attempts file: breaks if the name is shared (finding 2).
  - Drift-Await's read of the capture record: survives, since `StartCapture` returns only once the new record carries the pid.
  - `RunCapture` backup: survives.
  - Plan-Burler-Review's handling of the amendment record: survives.
- D6:
  - `runfsm` derivation: breaks (finding 1).
  - `planPass` and `drivable`: break (finding 1).
  - runnotice dead-driver and quiet checks: break (finding 1).
  - slotsTaken with `NoSlot`: survives as stated.
  - hub stop/start and hibernate reopen: untraced (finding 7).
- D7: decision add refusals (judge open, no Plan-Write row): neither applies before Drift-Verify, so it survives.
- D8 and D9: cancel, discard and takeover leave the mark stale (finding 4); whole-entry upsert unconfirmed (finding 5).
- D10: no existing reader.

**Tool calls**

- Read `mergerecord.go` lines 40–75 and grepped `AlignedTip`: the context lacked how the aligned tip is read.
- Read `parentalign.go` lines 320–360 and grepped yield persistence in `shedengine`: the context lacked the alignment fallback and whether a yield persists anything.
- Grepped the `passes.go` function headers and the stall code: the context lacked how dobby chooses passes for a running run.
- Grepped `battenshed` and `runnotice` for stall: the context lacked which notices fire on an idle or yielded child.
- Read `runnotice.go` lines 1–30 and grepped quiet and dead driver: the context lacked the dead-driver condition's trigger.

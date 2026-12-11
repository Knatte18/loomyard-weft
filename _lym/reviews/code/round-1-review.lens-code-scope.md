```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the decision record.

**Decisions** (the five goal points under `## Goal`; the record has no `Added after Discussion` entries):

- **G1:** an inherited slot is accepted only when its holder record's pid is an ancestor of the caller.
  - Built by C1, C2 and C3.
- **G2:** `line.json` is removed when the line ends, and the kill matches the leader's exact recorded start time.
  - Built by C4, C5 and C9.
- **G3:** the last stamp is kept per process, or the stem gets a sequence number.
  - Built by C6.
- **G4:** the doc states the bound per attempt and names the retry and the budget re-run, or the whole hold is capped.
  - Built by C7.
- **G5:** `runCard`'s comment is corrected, or the edited line is refused.
  - Built by C8.

**Changes:**

- **C1** traces to G1: `gateslot/pool.go` `Inherited` now does a stat, the lock probe, a read of the holder record and the ancestor check.
  - The stat stops the probe creating a lock file. G1's own text names that as part of the fault.
  - Moving the parsing into `readHolder` and reusing it in `Holders` is forced by C1: one parser of the holder record now has two callers.
  - The `holder.PID == os.Getpid()` acceptance goes past G1's "ancestor" wording. See F1.
- **C2** is forced by C1: `gateslot/doc.go` and the Inheritance section of `gatecli/doc.go` describe the new rule.
- **C3** is forced by C1:
  - `pool_test.go` `TestInherited` gains rows for an ancestor, the caller, a pid with no process and a missing lock file.
  - The integration subtest in `test_integration_test.go:1291` is inverted to a non-ancestor sibling.
- **C4** traces to G2: `cardverify.go` `removeLine` runs after `RunLine`, and a line is added to the `gatecli/doc.go` card-verify section.
- **C5** traces to G2: the leader start-time check in `tied_linux.go` `killTreePlatform`.
  - Forced by C5: the doc lines in `tied.go` and `tied_linux.go`, and the reworked `tied_linux_test.go` `TestKillTree`.
- **C6** traces to G3: `runstamp.go` `stampSequence` and `runRecordStamps`, the removal of `execution.lastStamp` and the `writeRecord` call in `run.go`.
  - Forced by C6: `run_test.go` `TestWriteRecord_...` and the file-header line.
- **C7** traces to G4: the Bound lines in `gatecli/doc.go`.
- **C8** traces to G5: `runCard`'s doc comment in `cardverify.go`.
- **C9** is forced by C4: `detachfront_integration_test.go` asserts that `line.json` is present while the line runs and absent once it ends.

Every goal point is built by at least one change, and no change is unrelated to the goal.

**Findings:**

- **F1**
  - **Severity:** LOW
  - **Class:** scope
  - **Location:** `internal/gateslot/pool.go#Inherited` (diff line `return holder.PID == os.Getpid() || proc.IsAncestor(holder.PID)`)
  - **Summary:** `Inherited` also accepts a slot that the calling process itself holds. G1 asks only that the holder be an ancestor of the caller.
  - **Evidence:**
    - The record's G1 fix line ("accept an inherited slot only when its holder record's pid is an ancestor of the caller") in `_lym/discussion/decision-record.md`.
    - `_lym/landing/summary.md`, under "Design decisions", justifies the widening by the drift capture test. That test is `internal/driftengine/capture_test.go:232-235`: it puts the process's own lease slot into `InheritedSlot`.
    - None of the production callers I read (`run.go:210`, `redfirstcheckout.go:395`, `detachfront.go:331`, `steprun.go:319`) reads a slot its own process holds. All of them read the slot from the environment the process was started with.
    - So the widening is forced only by a test, not by a production path.
  - **Fix:** either drop the `os.Getpid()` case and let the capture test take its slot from a child process, or keep the case and have the parent rule on it as an accepted widening. The second is a decision for the parent, not the fixer.

Tool calls: none; everything I needed was already in context. I created no throwaway repositories.

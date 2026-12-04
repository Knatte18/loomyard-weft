```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set (F1–F6) for sibling text or code left out of step with the changes.

**LOW — the batch-wait statements still say every first pass waits (F6 twin)**
- Changed text: `finalize.go` `Call`, the `if !front && fz.preVerified.taskHead == ""` condition.
- Stale siblings:
  - `finalize.go` `Call` doc: "A first pass whose entry has no outcome then waits up to landing.batch_wait_min".
  - `doc.go:63`: "Between the entry and the lock, a first pass waits up to `landing.batch_wait_min`".
  - `doc.go:74`: "Finalize pre-verifies before the batch wait and the lock wait".
  - `docs/overview.md` Finalize paragraph: "It then waits up to `landing.batch_wait_min`".
- Why they are stale: a first pass whose pre-verify stands now skips `gatherBatch`.
- The `doc.go` and overview edits cover only leading a batch and gating, not this skip.

**LOW — the overview now puts the pre-verify after the waits**
- Changed text: the new `docs/overview.md` lines that replace "Under the lock it merges the parent again…".
- Mismatch: they follow the batch-wait and lock-queue sentences.
- The code and `doc.go:74` run the pre-verify before the batch wait and the lock wait.

**LOW — `gateAndFix` and `runFixer` docs omit the new nil return**
- Changed text: `finalize.go` `runFixer`, which now returns nil with no fixer run when `landedWhilePreVerifying()` is true.
- Stale docs:
  - `gateAndFix` says "It returns nil when the tree passed and its change is settled, and the caller proceeds."
  - The `runFixer` doc lists only fixed, spent and halt ends.
- The `preVerify` doc does cover the case, so only these two docs are out of step.

Everything else agrees: the `Call` doc's pre-verify lines, the `preVerify` doc, and the F5 `SlotsFlag` text match their `SwappedFlag` twin.

Tool calls: none; my context already held every changed file.

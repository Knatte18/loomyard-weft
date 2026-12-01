```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. Map each change in the diff to the decision record's goal points, and each goal point to the changes that build it.

**Decisions.** The record holds the board entry alone and has no `Added after Discussion` entries.
- G1: Drift-Recheck follows a renamed or split test whose check still applies, instead of halting for a trailer (issue #322). If the trailer stays required, the fixer and fixer-review prompts are told about `Loosened-Check:`.
- G2: The capture child that misses its 30s start window is stopped or reaped. The window is widened, or the start is retried once before the halt (issue #358).
- G3: When Darn-Write is stuck after its gate attempts, the run stays blocked so `lym drift amend` is admitted until the parent amends and resumes (issue #349).

**Per change:**
- C1, the judge, fragment and rubric wording on a renamed or split successor (`drift-template-judge.md`, `loom-fragment-loosened-check.md`, `loom-rubric-code-review.md`) → G1.
- C1a, the `driftengine/doc.go` judge paragraph → forced by C1 (its doc goes stale otherwise).
- C2, `StartCapture` ending a missed child through runproc and retrying once (`spawn.go` loop, `startDetached`, `endChildren`, `captureStarts`) → G2 (reap, and retry once).
- C3, the start window paused while a gate wait record names the child, with a queued wait from one to thirty seconds (`awaitStart`, `queuedForSlot`, `nextQueueWait`, the slot-queue constants) → G2 ("investigate why the child took over 30s… widen the window"). The queue is the cause the investigation found, so this is a targeted way of widening the window.
- C3a, the `SpawnRequest.WaitDir` field and both callers (`driftcli/cli.go`, `loomcli/driftwiring.go`) → forced by C3.
- C3b, the `daemonwakeups_test.go` file list and the `PATTERN-daemon-wakeups.md` bullet → forced by C3, since the rule document names unbounded waits.
- C2/C3 tests (`spawn_test.go` subtests) and the `driftengine/doc.go` StartCapture paragraph → forced by C2 and C3.
- C4, the `StuckGateParent` cause (`shedengine/producer.go`) → G3.
- C5, `MultiLLMProducer.ParentSettlesGates` and `gateStuckCause` on the chair and writer paths (`multillm.go`, `gateattempts.go`) → G3.
- C6, Darn-Write wiring `ParentSettlesGates(gateDrift)` and the `gateDrift` constant replacing the `"drift"` literal (`entries_darnwrite.go`, `entries_gate.go`) → G3. The constant is forced by the shared name under PATTERN-code-conventions.
- C7, the driver rule handing a `gate-parent` stop back (`driverules.go`, `sheddriver/doc.go`) → G3.
- C8, the `gate-parent` stop classed as `run-question` (`stopidentity.go`, the `stopclass.go` comment) → forced by C7, because every hand-back stop records a settlement class.
- C9, the `darn-recipe.yaml` comment → forced by C6, since the comment described the old exhausted-gate path.
- C4–C7 tests (`multillm_test.go`, `entries_darnwrite_test.go`, `driverules_test.go`) → forced by their changes.
- C10, commits ae9bf6b and 601df0d, which rewrap comments only in `spawn.go`, `producer.go`, `entries_darnwrite.go` and `stopclass.go` → forced by C2–C8 (the comment lint on lines those changes added).

**Per decision:**
- G1 → C1 and C1a. The trailer clause is conditional and is already met: `burler-step-fix.md:134` includes `loom-fragment-loosened-check`, and the rubric carries the Loosened checks bullet.
- G2 → C2, C3, C3a and C3b.
- G3 → C4 through C9.

**Findings:** none. Every change traces to G1, G2 or G3 or is forced by a traced change, and each goal point is built by at least one change. Nothing in the diff goes beyond what the record asks for.

No throwaway repositories created.

Tool calls:
- `git show --stat` of ae9bf6b0a and 601df0d13, to see which files the two comment-only commits touch; the diff pieces merge them into the per-package diff, so they could not be told apart there.

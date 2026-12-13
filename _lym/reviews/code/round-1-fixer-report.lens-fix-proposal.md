```yaml
lens: fix-proposal
outcome: reported
```

Task: challenging the review's proposals that the fix carried out (F1, F3, F4, F6).

**1. LOW: `FlagTriageBatchCap`, the hub-file branch (`internal/dobbyengine/reinterpret.go`)**

The proposal to flag any set value also flags the new default, with a way forward that changes nothing.
- The walk runs `configsync.ReconcileHubWideAt(... SeedDefaults: true)` before `applyReinterpretations` (`internal/hubreconcile/walk.go:291`, then `:307`).
- A hub that had no `beam.yaml`, or one without `triage_batch_min`, therefore gets the template's 240 seeded first. This is inferred from the `SeedDefaults` option; I did not open `configsync`.
- That hub's orch is then mailed `sets beam.triage_batch_min: 240 … to let them wait longer, run lym config beam --set triage_batch_min=240`.
- Any hub value of 240 or more gets the same advice, which would not lengthen the wait, or would shorten it.

**2. LOW: the `sweepCandidates` skip of notes waiting for their run (F3)**

The sweep descriptions elsewhere still give the old skip list and timing.
- `docs/overview.md:2435-2439` says the sweep takes "a note triage does not cover" and then lists what it skips. A note waiting for its run is missing from that list.
- `internal/dobbyengine/doc.go:953-957` has the same list with the same gap. Only the run-wait bullet at `:894` got "a sweep line included".
- As proposed, the skip also holds uncovered notes (`waitsForItsRun` does not check `covered()`). The sweep used to take those at once, and neither place says they now wait.

No findings for F4 or F6. For F4, the other place that sets `StrandName` on a board, the dobby's `moduleBoard`, signs as a program name with no task slug, so it loses no stamp.

Tool calls:
- Grep of `internal/hubreconcile/walk.go` and the sweep wording in the docs: my context lacked the walk's step order and the sweep descriptions.
- Numbered lines of `walk.go`, `docs/overview.md` and `internal/dobbyengine/doc.go`: my context lacked those spans.

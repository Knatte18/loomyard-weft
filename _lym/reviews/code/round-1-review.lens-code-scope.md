```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's goal points; I made no tool calls.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds the board entry, and the record has no `Added after Discussion` entries.

- **G1.** A run reaching Finalize estimates when each other run of the same parent will reach Finalize.
- **G2.** It waits only for a sibling whose estimate falls within the window, so they land as one batch and share one Finalize gate.
- **G3.** When every estimate is past the window, it lands at once without waiting.
- **G4.** A new key, such as `landing.batch_wait_min`, sets the window, and 0 keeps today's behaviour.
- **G5.** The wait must not hold the parent lock (from the entry's trade-offs).
- The other two trade-off bullets, each landing waiting up to the window and a failed batch bisecting, are costs to weigh, not changes to build.

**Per change:**

- **C1. Config key.** `config.go` adds `BatchWaitMin` and `BatchWait` and classifies the key `CategoryCrossPair` in `ConfigSpec`. `keynames.go` adds `batchWaitMinKey`, `template.yaml` adds `batch_wait_min: 10`, and `config_test.go` adds `TestConfig_BatchWait` and the template-default assertion.
  - Traces to G4.
  - The classification is forced by the rule that every template key is classified.
  - Reading a value below 0 as 0 follows the convention `batch_max` sets.
- **C2. Wait loop.** `finalize_gather.go` adds `gatherBatch`, `queueHoldsFullBatch` and `runsDue`, and `finalize.go`'s `Call` hooks in `gatherBatch` between `joinQueue` and `landUnderLock`.
  - Traces to G2, G3 and G5.
  - Each extra early exit refines G2 and adds no new scope:
    - a full batch exits because the batch can take no more;
    - a front pass and a batch size of 1 exit because neither can lead a batch;
    - a pause exits too.
- **C3. Estimate.** `timeToFinalize`, `currentRow`, `rowEnteredAt`, `rowMedians`, `rowVisits` and `parseStamp`.
  - Traces to G1. The entry leaves the method to the Discussion.
- **C4. Seams.** `deps.go` adds `GatherDeps`, `GatherRun` and the `Deps.Gather` field.
  - Forced by C2 and C3.
- **C5. Reader and wiring.** `internal/loomcli/landinggather.go` adds `gatherRuns` and `readGatherRun`, and `landingdeps.go` fills `Gather`.
  - Forced by C2 and C3: production reads of the in-flight runs.
- **C6. Tests.** `finalize_gather_test.go` adds `TestTimeToFinalize`, `TestRowMedians`, `TestGatherBatch` and `TestGatherBatch_Cancelled`.
  - Forced by C2 and C3.
- **C7. Seam guards and fixture.** The battencli and loomcli `wire_seams` / `wiring_*` tests, `landingdeps_test.go` and envkit's `LandingDeps` with its tests.
  - Forced by C4.
- **C8. Docs.** `docs/overview.md`, `doc.go`, the `Call` doc comment in `finalize.go` and `pattern/PATTERN-landing.md`'s Gather bullet.
  - Forced, because C2 makes the landing sequence those documents describe stale.

**Per decision:**

- **G1:** C3 and C5. It is only partly built, because `timeToFinalize` gives no estimate for a sibling already at Finalize that has not yet joined the queue. That is a behaviour against the entry, not unrequested scope, so I leave it to the correctness lens and the handler.
- **G2:** C2 and C3.
- **G3:** C2, where `runsDue` returning nothing makes the run go to the lock at once.
- **G4:** C1.
- **G5:** C2, since `gatherBatch` runs before `landUnderLock` takes the lock.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it. No `Pattern-Departure:` trailer is needed.

Tool calls: none.

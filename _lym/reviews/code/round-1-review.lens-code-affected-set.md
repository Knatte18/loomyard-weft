```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **The farm job's `RunResult` gains `Written` and `WrittenUnnamed`** (`cmd/lym/farmjob.go`, `farmwire.RunResult`).
   - Covered: the frozen-shape test in `pairing_test.go`, the `farmwire/doc.go` text, `farmserve` `runSession.run`, the caller's `copyBackWritten`.
   - Not covered: the job stand-in `lymnet/testkit/farmstart/jobs.go` and its contract test `TestFarmJobs_TheStandInAnswersAsTheGateDoes` (finding F1).
2. **`resultsFileChunks` is refactored onto `readRegularFile` and `chunkPieces`.**
   - Covered: `lymnet/farmserve/results_test.go` still calls `resultsFileChunks` with the same signature. Its rows (three chunks, empty, missing, linked, FIFO, over limit) still apply.
   - `farmResultsOutput` has no reference left anywhere.
3. **`ResultsBufferBytes` changes meaning, and `resultsBuffered` is renamed to `chunksBuffered`.**
   - Covered: `relay.go` is the only reader, and the `mux.go` and `farmlisten/doc.go` texts are updated.
   - `relay_test.go:38-44` still drives only results chunks against the shared bound. It holds without change, since the bound grew.
4. **New frame `FrameWrittenChunk` = 30.**
   - Covered: the mux routing and `TestMux`, `listenerFrames` in `channel.go`, `relay.deliver`, `socket.sendWrittenChunk`, `lease.readRun`, the frame-value pin in `pairing_test.go`, and the `farmwire` and `farmlisten` docs.
5. **`ProtocolVersion` goes from 17 to 18.**
   - Covered: no other code, test or doc pins the number. A grep of `.go` and `.md` files found only `messages.go:8`.
6. **`gaterun.Attempt.ListWritten` and `AttemptResult.Written`, plus the `StrayLine`/`strayLineOf` split.**
   - Covered: `StrayLine` keeps its signature for `gatecli` `runTierChecked` (`tierrun.go:225`).
   - The `gaterun/doc.go` bound is added, and `TestRunAttempt` gains a row.
   - The only setter of `ListWritten` is `cmd/lym/farmjob.go`.
7. **Stray files now come back to the worktree, and `runTierChecked` skips a line equal to `strayLine`.**
   - Covered: `TestSeesTheWorktree` and the `runAttemptRows` stray row are updated.
   - The `gatecli/doc.go:630-634` "Stray files" section does not contradict the new behaviour.
8. **User-facing behaviour: copy-back, the copied-back and dropped lines, and the `--host local` way forward.**
   - Covered: the `gatecli/farmdoc.go` text and the `pattern/PATTERN-gate-farm.md` "What travels back" clause.
   - Not covered: `docs/gate-farm.md`, the operator-facing farm doc (finding F2).
9. **Commit messages.**
   - Both commits match the diff.
   - The `Root-Cause:` trailer on 63f35aa names the defect the diff removes: no route carried the tree's writes back.
   - There is no `Pattern-Departure:` or `Loosened-Check:` trailer. None is needed: the changed assertion in `TestSeesTheWorktree` (`left.txt` absent → present) follows the Goal's change of behaviour, and nothing was loosened.
10. **Declared PATTERN changes:** the directive declares none, so there is nothing to check.

**Findings**

- **F1 — MEDIUM — consistency**
  - Location: `lymnet/testkit/farmstart/jobs.go:51`, with `cmd/lym/farmjob_integration_linux_test.go:26`.
  - Summary: the gate's job now names the files the commands wrote (`ListWritten: true`, `Written`, `WrittenUnnamed`), and `farmserve` acts on them by sending written chunks. The job stand-in that the network module's tests run lists no written files.
  - The contract test `TestFarmJobs_TheStandInAnswersAsTheGateDoes` has no row whose commands write a file in the tree. Its `cmp.Diff(gate, standIn)` (`farmjob_integration_linux_test.go:118-119`) therefore never meets the new fields, so the stand-in diverges from the gate on any job that writes a file.
  - PATTERN-test-stand-ins requires an outside stand-in to be held by its contract test, and this new behaviour is outside that contract. No `lymnet` test can drive `sendWrittenFiles` or the written-chunk relay through the stand-in.
  - Fix: have the stand-in list the written files the way the gate does, and add a contract row whose commands rewrite a tree file and create a new one.
  - Evidence: `jobs.go` lines 40-120 never set `Written` or `StrayFiles`; the contract rows are at `farmjob_integration_linux_test.go:55-66`.
- **F2 — LOW — consistency**
  - Location: `docs/gate-farm.md:775-778`.
  - Summary: the operator's farm doc says what comes back from a farm run (the JUnit file and its 32 MiB bound), but not the new copy-back. It does not mention the written files coming back to the worktree, the copied-back and dropped stderr lines, the 32 MiB and 200-name bounds, or `--host local` as the way forward for a dropped write.
  - The diff documents this in Go package docs and the pattern background only.
  - Fix: add a short paragraph beside line 778.
  - Evidence: `docs/gate-farm.md:777-778`.

**Tool calls**

1. grep across the repo for `farmResultsOutput`, `resultsFileChunks`, `ResultsBufferBytes`, `resultsBuffered`, a pinned protocol version and `FrameResultsChunk` users: the callers and tests of renamed or changed symbols were not in context.
2. grep of `relay_test`, the stray mentions in the docs, the stand-in contract test and doc wording about writes coming back: the readers of the changed bound, behaviour and docs were not in context.
3. grep of `docs/gate-farm.md` and a read of `gatecli/doc.go:615-640`: the operator doc and the stray section were not in context.
4. Read of `docs/gate-farm.md:760-819`: needed the text around the JUnit-return paragraph.
5. Read of the stand-in contract test head: to see whether it compares `RunResult`.
6. Read of `farmstart/jobs.go` and the contract test's rows and diff: to check whether the stand-in sets `Written` or `StrayFiles`.

I created no throwaway repository.

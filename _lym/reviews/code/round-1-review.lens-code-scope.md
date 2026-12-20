```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the Goal points it builds. No `Added after Discussion` entries exist.

**Decisions (the Goal points under `## Goal`)**
- G1, from "What to do": a gate call that passes `-update` should run locally, or say that the farm drops written files. Scope amends this to copy-back with no fallback.
- G2, from Scope: cover any farm run whose tests write files in the tree, not only `-update`.
- G3, from Scope: copy the written files back to the worktree, and never fall back to this machine.
- G4, from Scope: until a write is copied back, the result says the farm dropped it.

**Changes and what they trace to**
- C1. The farm runner lists written files: `gaterun` `ListWritten`, `stampFiles`, `writtenFiles` and `strayLineOf`, plus `cmd/lym/farmjob.go` with `ListWritten: true` and the `MaxWrittenNamed` split. Traces to G2 and G3.
- C2. `farmwire` gains `WrittenChunk`, `FrameWrittenChunk` = 30, `RunResult.Written`/`WrittenUnnamed`, `SocketMessage.WrittenChunk`, `MaxWrittenBytes`, `MaxWrittenNamed`, the larger `ResultsBufferBytes`, the mux routing and `ProtocolVersion` 18. Forced by G3's transport.
- C3. `farmserve` gains `sendWrittenFiles` and `writtenFileChunks`, and extracts `readRegularFile` and `chunkPieces` out of `resultsFileChunks`. Traces to G3; the refactor is forced so both file kinds share one reader.
- C4. `farmlisten` relays the new frame: `listenerFrames`, `isChunk`, `chunksBuffered`, `deliver`, `sendWrittenChunk`, `FarmWrittenReceiver` and `readRun`. Traces to G3.
- C5. `gatecli` gains `farmWrittenFiles.ReceiveWritten`, `copyBack`, `copyBackWritten` with its copied-back and dropped lines, and `farmRunOutput`. Traces to G3 and G4.
- C6. `runTierChecked` skips a line equal to `result.strayLine`. Forced by C5: stray files now come back, and the local stray check would repeat the farm's line.
- C7. Tests: `TestFarmWrittenFilesCopyBack`, the new `TestRunAttempt` row, the live-farm attempt rows, `TestSeesTheWorktree` now wanting `left.txt` present, the `TestMux` row and the frozen-shape rows. Forced by C1–C6.
- C8. Docs and comments: `farmdoc.go`, `gaterun/doc.go`, `farmserve/doc.go`, `farmwire/doc.go`, `farmlisten/doc.go`, file headers, and `pattern/PATTERN-gate-farm.md`'s new "What travels back" clause. Forced by C1–C5.
- No change traces to no decision, so there is no unrequested scope.

**Decisions and the changes that build them**
- G1: built through its Scope amendment, by C1–C5.
- G2: C1 and C5. This holds only for untracked, non-ignored regular files; see finding 2.
- G3: C1–C5. No fallback is added.
- G4: C5, but only for a finished run whose result names the files; see finding 1.

**Findings**

1. **MEDIUM, scope** — `internal/gatecli/farmattempt.go:769-771` (`if finished { copyBackWritten(...) }`).
   G4 is built only when the run is finished and its result names the writes. On every other end, writes the farm drops leave no line saying so:
   - The caller's allowance passes (`EndDeadline`).
   - The call is cancelled.
   - The connection is lost (`EndNoResult`).
   - The result is dropped because it does not fit a frame: `connection.go:818-822` drops a `RunResult` over `MaxFrameBytes` (64 KiB). `Written` can hold 200 paths, so long paths reach that size, and the run's writes vanish silently.
   - The farm's after-run listing fails: `gaterun/attempt.go:193-197` returns before `Written` is set, so nothing is named.

   Evidence: `farmattempt.go:687-718` and `769-771`, `lymnet/farmserve/connection.go:811-825`, `internal/gaterun/attempt.go:192-202`.
   Fix: on these ends, add a cause line that the run's writes in the farm's tree, if any, were not copied back, with `--host local` as the way forward. Also cap `Written` by encoded bytes, not only by count, so the result always fits its frame.

2. **MEDIUM, scope** — `internal/gaterun/strayfiles.go:92-106` (`writtenFiles`).
   G2 asks to cover any write a farm run makes in its tree. Several kinds of write are dropped with no line, against G4:
   - Writes to ignored paths: the listing is `ls-files --others --exclude-standard`, and a local run leaves such files in the worktree.
   - Non-regular results, such as symlinks: `writtenFiles` skips any non-regular file.
   - Deletions and renames: only the new name comes back. The summary states the deletion bound, but the result never names it.
   - Mode-only changes: `copyBack` skips a file whose content is equal, and `WriteFile` never changes an existing file's mode.

   Evidence: `strayfiles.go:23` and `95-97`, `internal/gatecli/farmresults.go` diff lines 243-248, summary line "Deletions a farm run makes in its tree are not carried back."
   Fix: name each such write the run cannot carry in the dropped line, such as ignored, non-regular, deleted or mode-changed paths. The other way is to carry them.

Tool calls: none. Every fact above was already in the inherited context.

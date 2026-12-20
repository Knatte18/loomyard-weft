```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete input through it and recorded whether the result is correct.

**Cases run**

- `cmd/lym/farmjob.go` `gateJobs.Run`:
  - With `ran.Written` nil: `unnamed` is 0 and `nil[:0]` is fine. Correct.
  - With 250 names: it keeps 200 and counts 50. Correct.
  - With 200 names of about 330 bytes each: the RunResult goes past `MaxFrameBytes` and the whole result is dropped. Wrong, finding F1.
- `gaterun.RunAttempt` with `ListWritten`:
  - The first listing fails: no stamps, no `Written`, and the unchecked warning prints. Correct.
  - The listing after the commands fails: it returns with `Written` empty, so the writes are lost without being named. Wrong, part of F2.
  - The new `TestRunAttempt` row (`golden.txt` grows from 4 to 12 bytes, `fresh.txt` is new, `kept.txt` is unchanged): it gives exactly those written files. Correct.
- `stampFiles` / `writtenFiles`:
  - A file whose stat failed before is counted as written. Correct.
  - A symlink the test made is skipped. A deletion is not seen. A mode-only change is listed, but nothing downstream carries it. Wrong, part of F2 and F3.
- `strayLineOf`: an empty `after` gives `""`. Correct, and it behaves exactly as the old `StrayLine`.
- `farmWrittenFiles.ReceiveWritten`:
  - The first call on the zero value creates the map. Correct.
  - A chunk for a file already ended is ignored. Correct.
  - A gap marks the file broken. Correct.
  - A chunk past the cap marks the file broken. Correct.
  - An empty file arrives as one chunk with null data and `Last` set, so it ends with nil data. Correct.
- `copyBack`:
  - `OpenRoot` fails: every name is returned as dropped and one warning is logged. Correct.
  - `../outside.txt`: `MkdirAll("..")` escapes the root, so the file is dropped. Correct.
  - Content the worktree already holds is skipped. Correct.
  - An existing file whose mode the farm changed: `WriteFile`'s mode applies only on create, so the new mode is lost. Wrong, finding F3.
  - The name `.git/hooks/pre-commit`, or `.git` itself in a linked worktree: `os.Root` admits both and the file is written. Wrong, finding F4.
  - The worktree holds a FIFO at the named path: `ReadFile` blocks the gate call. Wrong, folded into F4's boundary note.
- `copyBackWritten`:
  - `Written` empty and `WrittenUnnamed` 0: returns early. Correct.
  - Some dropped plus unnamed: one line, appended to the causes, and the outcome is left as it was. Correct.
  - `WrittenUnnamed == 1` prints "1 files it did not name". Finding F6, a NIT.
- `runFarmAttempt`:
  - `finished == false` (deadline, cancel, no result, the F1 overflow): nothing is copied back and no line says the writes were lost. Wrong, finding F5.
  - `finished` with no verdict (refusal, low free space): copy-back still runs. Correct.
- `farmRunOutput`:
  - `results` nil: `ReceiveResults` drops the chunk, which matches the old `counter`-only output.
  - `lease.go:191-192` makes the only two type assertions, so no behaviour changes for tiers without a results file. Correct.
- `runTierChecked`, `line == result.strayLine`:
  - The farm's stray files are all copied back: the lines are equal and the line is not repeated. Correct.
  - One stray file is dropped (over 32 MiB, unnamed, or not a regular file): the local listing holds fewer files, so a second, different stray line joins the causes and replaces `strayLine`. The outcome stays failed, so only the reporting is wrong. Finding F7.
- `farmserve` `readRegularFile` / `chunkPieces` / `resultsFileChunks` / `writtenFileChunks`:
  - Empty data gives one nil piece with `Last` set. Correct.
  - A 33-KiB file gives chunks at offsets 0 and 32768. Correct.
  - A symlink is refused by `Lstat`. Correct.
- `runSession.sendWrittenFiles`:
  - The first file is 40 MiB and the second 1 KiB: the first is refused against `left`, the second is sent, and the caller names the first as dropped. Correct.
  - Sends happen before the deferred `dir.empty`. Correct.
  - Chunks, then the end frame, go out in order from one goroutine. Correct.
- `farmlisten` relay `receive` / `next` / `deliver`:
  - A written chunk counts against `chunksBuffered`, and `next` takes it off. Correct.
  - `deliver` to a client without `sendWrittenChunk` drops it. Correct.
  - Worst case of 32 MiB results plus 32 MiB written files: base64 makes it about 1.34×, plus 200 path headers, about 88 MiB in all, under the 128 MiB bound. Correct.
- `socketClient.sendWrittenChunk`: a body that does not decode is logged and dropped, and the caller then names a gap. Correct.
- `FarmLease.readRun`: an error from `ReceiveWritten` sets `outputErr`, and a nil `WrittenChunk` is ignored. Correct.
- `farmwire` `Mux.Serve`: the switch routes frame 30 by run id. Correct.
- `TestFarmWrittenFilesCopyBack`: each row's assertions hold under the trace of `copyBack` above. Correct.
- Integration rows: they run one after another (`t.Run`, no `t.Parallel` per row), and the cleanups remove `golden.txt` and `left.txt`. Correct.

**Findings**

- **F1.** MEDIUM, design. `cmd/lym/farmjob.go:65-78` and `lymnet/farmwire/runmessages.go:33-34` (`MaxWrittenNamed`).
  - Summary: `MaxWrittenNamed` bounds how many paths the result names, not how many bytes they take. If the 200 named paths average more than about 315 bytes, or `encoding/json` escapes `&lt;`, `&gt;` or `&amp;` in them, the encoded RunResult passes the 64 KiB frame cap. `sendRunEnd` then drops the whole result, so a run that passed loses its verdict and every write without a word ("the farm run ended with no result").
  - Evidence: `lymnet/farmserve/connection.go:818-822` (oversize result dropped); `lymnet/farmwire/conn.go:21` (`MaxFrameBytes = 64 &lt;&lt; 10`); `cmd/lym/farmjob.go:65` (count-only cap).
  - Fix: cap the names by their encoded bytes against the frame budget, and count the rest in `WrittenUnnamed`.
- **F2.** MEDIUM, design. `internal/gaterun/strayfiles.go:92-106` and `internal/gaterun/attempt.go:192-197`.
  - Summary: some writes in the tree reach neither copy-back nor the dropped-files line:
    - a deletion;
    - a symlink the test made, or a file it replaced with one (`!IsRegular`, then `continue`);
    - a write to an ignored path;
    - every write, when `git ls-files` fails after the commands (an early `return` leaves `Written` empty).
  - The caller sees nothing for any of them, against the Goal's "Until a write is copied back, the result says the farm dropped it".
  - Evidence: `strayfiles.go:96-97`; `attempt.go:193-196`; `copyBackWritten` returns early when both `Written` and `WrittenUnnamed` are empty (`internal/gatecli/farmresults.go:266-268`).
- **F3.** LOW, design. `internal/gatecli/farmresults.go:243-249`.
  - Summary: a change of mode only is listed as written (`fileStamp` includes the mode). `copyBack` then skips it because the content is equal, and names it neither copied nor dropped.
  - A file whose content and mode both changed is written with its old mode, since `WriteFile`'s `perm` applies only on create, yet it is reported as "copied back".
  - Evidence: `strayfiles.go:75` (mode in the stamp); `farmresults.go:243-248`.
- **F4.** MEDIUM, design. `internal/gatecli/farmresults.go:229-257` (`copyBack`).
  - Summary: the paths the farm names are written into the worktree after only the `os.Root` check. A farm, which is another machine across a trust boundary, can name `.git/hooks/&lt;hook&gt;` in a prime checkout, or `.git` itself, which is a regular `gitdir:` file in a linked worktree. The first runs code on the caller and the second breaks the worktree's repository.
  - git itself never lists such paths, so the caller can refuse any name under `.git`.
  - A FIFO in the worktree at a named path also blocks `worktree.ReadFile` (`farmresults.go:243`) for good.
  - Evidence: `farmresults.go:242-249`. Nothing checks the names before writing.
- **F5.** MEDIUM, design. `internal/gatecli/farmattempt.go:769-771`.
  - Summary: copy-back and its dropped line run only when `finished`. A run that ended with no result (the caller's deadline, a lost connection, the F1 overflow) may have written files, and the result never says they are lost.
  - Evidence: `farmattempt.go:769-771`; `farmattempt.go:710-717` (the unfinished ends).
- **F6.** NIT, consistency. `internal/gatecli/farmresults.go:282`.
  - Summary: `fmt.Sprintf("%d files it did not name", …)` prints "1 files" when one file is unnamed.
- **F7.** LOW, design. `internal/gatecli/tierrun.go:230`.
  - Summary: the duplicate stray line is suppressed only when the farm's line and the caller's line are byte-equal. The two listings differ whenever a stray file could not come back (it was dropped, unnamed, or not a regular file), or the farm runs a lym build whose stray-line wording differs.
  - When they differ, a second, different stray line goes to stderr and the causes, and replaces `strayLine`.
  - Evidence: `tierrun.go:225-236`; `farmattempt.go:747-751`.

**Tool calls**

1. `grep` of the type assertions on `output` in `farmlisten`, the opening of `runAttemptRows` and its row loop, `farmRig.write`, and how `Tier` reaches the farm job. The manifest did not show whether `farmRunOutput` changes another assertion, nor whether the integration rows run in parallel on the shared prime.

I created no throwaway repository.

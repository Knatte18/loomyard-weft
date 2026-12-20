# Copy files a farm run writes in its tree back to the worktree

A `lym gate test` call whose tier ran on the farm reported a pass and dropped every file the tests wrote in the tree.
Regenerating a golden file with `-update` left the worktree's copy stale, and nothing in the result said so; only `--host local` wrote the file.
The farm run's tree lives in the farm's run directory, and no part of the route carried the run's writes back to the caller.
The fix covers every write a farm run makes in its tree, not only `-update`, and keeps the run on the farm.

Closes #512
Closes #513

## What changes

- **The farm runner lists what the commands wrote.**
  `gaterun.Attempt` gains `ListWritten`, which the farm's job runner sets.
  The attempt stamps the tree's untracked, non-ignored files before the commands, by size, modification time and mode.
  Afterwards `AttemptResult.Written` lists the regular files that are new or whose stamp changed.
  The farm tree's repository tracks no file, so on the farm this covers every file the run's exclude patterns do not ignore.
  The result names at most `farmwire.MaxWrittenNamed` of them in `RunResult.Written` and counts the rest in `WrittenUnnamed`.
- **The farm server sends them back.**
  After the results file, `runSession` reads each named file as the run's identity, through an `os.Root` of the tree, regular files alone.
  It sends each file in the new `FrameWrittenChunk` frames as `WrittenChunk` pieces, at most `farmwire.MaxWrittenBytes` (32 MiB) of files in all.
  `readRegularFile` and `chunkPieces` now serve both the JUnit file and the written files.
- **The listener relays them.**
  The mux routes the new frame by run id, and the relay buffers it under the chunk bound beside the results chunks.
  `ResultsBufferBytes` grows to hold both.
  The unix socket carries it as `SocketMessage.WrittenChunk`, and `FarmLease.Run` hands it to an output that implements the new `FarmWrittenReceiver`.
- **The gate call copies them into the worktree.**
  `runFarmAttempt` collects the chunks in `farmWrittenFiles` and, once the run has a result, writes each whole file into the worktree through an `os.Root` of it.
  A file whose content the worktree already holds is left untouched, so a test that rewrites a file unchanged prints nothing.
  A stderr line names the files copied back.
  A file the farm named but did not send whole, one that could not be written, and every unnamed one are dropped.
  A stderr line that is also a failure cause names them, with `--host local` as the way forward.
- `farmwire.ProtocolVersion` rises to 18, since `RunResult` and `SocketMessage` gain fields and a frame type is added.

## Design decisions

- **Stray files come back too.**
  A new non-ignored file is now copied into the worktree, which is where a local run leaves it.
  The caller's own stray check after the tier then sees it and gives the same line the farm gave.
  `runTierChecked` skips a line equal to the result's `strayLine`, so it is not repeated.
  The farm worktree flow test now wants the stray `wt/left.txt` present in the caller's worktree, where it wanted it absent; the ignored files still stay away.
- **Detection by stamp, not content.**
  A write that leaves size, modification time and mode unchanged goes unseen, which the `gaterun` package doc states as a bound.
  Copy-back compares content against the worktree, so a stamp change with the same bytes writes nothing.
- **Dropped writes are named, not failed.**
  Failing the run would hide a test verdict that is still valid.
  The dropped line joins the causes, so it shows in a failure report and on stderr for a pass.
- Deletions a farm run makes in its tree are not carried back.

## Tests

- `TestFarmWrittenFilesCopyBack` in `internal/gatecli` is a new top-level test.
  No test of that package covered joining written chunks or copying them into a worktree.
  Its rows cover a file in two chunks, a new file in new directories, unchanged content, a gap, a file never sent, one past the cap and a path outside the worktree.
- `TestRunAttempt` in `internal/gaterun` gains a row in which new and changed files are listed as written.
  Every other row checks that an attempt that does not ask lists none.
- The live-farm attempt rows in `internal/gatecli` gain a row in which a rewritten file comes back to the worktree with the copied-back line.
  The stray-file row now also checks that the file came back.
- The frozen-shape test in `lymnet/farmwire` pins frame type 30, the `WrittenChunk` fields and the new `RunResult` and `SocketMessage` fields.
  The mux test routes a written chunk to its run.

## To check by hand

- Only compile and vet checks of the changed packages ran here, and no test ran.
  The live-farm flows in `internal/gatecli` (`TestFarmLeaseFlowsOnOneLiveFarm`, `TestFarmWorktreeFlowsOnOneLiveFarm`) and `TestRunAttempt` need a run.
  So do the `lymnet/farmwire`, `farmlisten` and `farmserve` tests, and `TestFarmJobs_TheStandInAnswersAsTheGateDoes` in `cmd/lym`.
- On a real farm, run `lym gate test` with `-update` on a package whose golden file changes, and check that the worktree's file is rewritten and the copied-back line names it.
- Peers must run this build before they take runs, since the protocol version rises.

## Merge danger

**Door:** two-way
**Blast radius:** farm

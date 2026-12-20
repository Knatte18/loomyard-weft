# Copy files a farm run writes in its tree back to the worktree

A `lym gate test` call that ran on the farm reported a pass and dropped the files its tests wrote in the tree.
Regenerating a golden file with `-update` left the worktree's copy stale, and nothing in the result said so;
only `--host local` wrote the file.
The fix covers writes by any test in a farm run, not only `-update`, and keeps the run on the farm.
Some writes still do not come back, such as deletions and writes to git-ignored paths.

Closes #512
Closes #513

## What changes

- **The farm runner lists what the commands wrote.**
  `gaterun.Attempt` gains `ListWritten`, which the farm's job runner sets.
  The attempt stamps the tree's untracked, non-ignored files before the commands, by size, modification time and mode.
  Afterwards `AttemptResult.Written` lists the regular files that are new or whose stamp changed.
  `RunResult.Written` names them up to `farmwire.MaxWrittenNamed` files and `farmwire.MaxWrittenNamedBytes` of names,
  and `WrittenUnnamed` counts the rest.
  `WrittenUncarried` counts deleted files and entries that are no regular file.
  `WrittenUnknown` says the files could not be listed.
- **The farm server sends them back.**
  `runSession` reads each named file as the run's identity, through an `os.Root` of the tree, regular files alone.
  It sends each in the new `FrameWrittenChunk` frames, at most `farmwire.MaxWrittenBytes` of files in all.
  `readRegularFile` and `chunkPieces` serve both the JUnit file and the written files.
- **The listener relays them.**
  The mux routes the new frame by run id, and the relay buffers it under one bound with the results chunks.
  `ResultsBufferBytes` grows to hold both.
  `FarmLease.Run` hands the chunks to an output that implements the new `FarmWrittenReceiver`.
- **The caller copies them into the worktree.**
  `runFarmAttempt` collects the chunks and, once the run has a result, writes each whole file through an `os.Root`
  of the worktree.
  A file whose content and executable bits the worktree already holds is left untouched.
  A stderr line names the files that changed.
  A file is dropped when it did not arrive whole, could not be written or was left unnamed by the result.
  So are a path through a `.git` entry and a path where the worktree holds something other than a regular file.
  A stderr line that is also a failure cause names or counts the dropped files,
  with the deletions and non-regular entries, and gives `--host local` as the way forward.
  Another such line says when the farm could not list the run's files.
- `farmwire.ProtocolVersion` rises to 18.

## Design decisions

- **Writes to git-ignored paths are neither copied back nor named.**
  Naming them would report ignored caches that tests leave behind.
  The farm tree's repository tracks no file, so a tracked file that an ignore pattern matches counts as ignored there.
  A run with `--host local` leaves such writes in the worktree.
- **Stray files come back too.**
  A new non-ignored file is copied into the worktree, which is where a local run leaves it.
  It still fails the run as a stray file.
- **Detection by stamp, not content.**
  A write that leaves size, modification time and mode unchanged goes unseen.
- **A dropped write does not change the verdict.**
  A run that dropped files can still pass, with the line on stderr.
  On a failure, the line is listed among the causes.
- Deletions a farm run makes in its tree are not carried back.

## To check by hand

- `internal/gaterun/strayfiles.go`, the written-files listing: writes to git-ignored paths are not named.
- `internal/gatecli/farmrun_integration_linux_test.go`: no passing test run covered the live-farm flows
  `TestFarmListenerLifeCycle`, `TestFarmLeaseFlowsOnOneLiveFarm` and `TestFarmWorktreeFlowsOnOneLiveFarm`.
  This call runs them:
  `lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmLeaseFlowsOnOneLiveFarm|TestFarmListenerLifeCycle|TestFarmWorktreeFlowsOnOneLiveFarm)$'`
- On a real farm, run `lym gate test` with `-update` on a package whose golden file changes,
  and check that the worktree's file is rewritten and the copied-back line names it.
- Peers must run this build before they take runs, since the protocol version rises.

## Merge danger

**Door:** one-way
**Blast radius:** farm

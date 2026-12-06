# Split the long scenario tests of pairteardown and boardcli

Two packages spent most of their test time in one serial scenario each:
`internal/pairteardown`'s tier2 `TestRun_TeardownScenario` and `internal/boardcli`'s tier1 `TestBoardServeScenario`.
This change splits each into a few broad tests and moves what needs no live rig to tier0.
Every behaviour the old tests pinned stays covered.

## `internal/boardcli`

A timed run of the old scenario showed where its time went.
Its `lym board serve` call, beside the server the first open started, took 5.0 s: the server's whole lock wait (`boardserve.DefaultLockWait`) before it answered "running".
The first open took 1.1 s, and the second 0.02 s.

- `serveCommand`'s body after its refusals is now `runServe(ctx, opts, out)`, which maps `boardserve.ErrRunning` to `{"ok":true,"running":true}`.
  The new tier0 `TestRunServe_BesideARunningServerReportsItRunning` holds the server lock, runs `runServe` with a 10 ms lock wait,
  and asserts exit 0, `running` true and no state file written.
  `boardserve`'s own tier0 test already pins that `Run` returns `ErrRunning` and writes nothing under a held lock.
- The tier1 test is now `TestBoardOpen_StartsTheServerFromThePrimeAndReusesIt`.
  It keeps the two real opens from the pair's worktree:
  the first starts the server from the prime's anchored directory, hands the stub opener the launcher and prints a tokenless address;
  the second reports `started` false and the same address.
  It copies the hub template, which the package's other tier1 test already builds, instead of building a new hub.

## `internal/pairteardown`

The old scenario added a hub pair, with a reed session and a stub driver strand, for each of its eleven steps, and ran them in series over one tmux server.

- **Claim steps.** Three steps only showed how a removal settles the board claim from real run files.
  The settlement rule was already pinned at tier0 through `TestTeardown_CallSequence`'s fake substrates.
  What the live steps added was the reading of the run files, and those reads are now tier0 rows in the new `TestClaimReads`:
  - the task worktree's status history, through the new `finalizeDone(task)`, which `childLanded` now calls after resolving the worktree.
    The rows cover no status file, a Finalize done and a Finalize stuck.
  - batten's seed and status on the prime, through `battenRunState`.
    The rows cover no seed, a seed with no status, and a seed with a running status.

  One removal step still holds a board entry at a run status and asserts it ends at draft, so the real board read and write stay covered live.
- **Refusal steps.** The task-dirtiness, sibling-dirtiness and busy-driver refusals each leave the pair as it was.
  They now share one pair in `TestRun_RefusalsLeaveTheSessionAndStrandsLive`, each step undoing its own setup.
  The step that re-anchors the pair comes last.
- **Removal steps.** These are split over two tests, each on its own hub and tmux server, so they run in parallel with the refusal test:
  - `TestRun_RemovalsEndTheSessionAndRemoveThePair` covers the plain removal with its draft claim, and the wait for a retiring driver with the archived report.
  - `TestEndSession_LoopHandOverAndGoneWorktree` covers the live loop and its step tree, the handed-over pair and the hand-removed worktree.
    The hand-removed worktree stays the last step, since it asserts that ending the hub's last session removes the server's socket file.

The test-time remeasure study's preamble and index entry record the two splits.

## Measurements

Each figure is from `lym gate test --wait --no-carry --host local --tier <n> ./internal/<pkg> -- -count=1 -v`, two runs per tier.
It gives the package's test time from `go test`'s `ok` line, then the call's wall time in parentheses.
The host was shared and heavily loaded throughout, with a load average of about 24 at the end.
Untouched tests swung as widely: `TestReadRunPulled` took 2 to 4 s in most runs and 29 s in one.

| Package, tier | Before | After |
|---|---|---|
| `pairteardown` tier0 | 2.20 s (5.4 s), 0.49 s (1.6 s) | 0.60 s (3.2 s), 2.37 s (4.0 s) |
| `pairteardown` tier1 | 4.86 s (5.8 s), 39.1 s (41.2 s) | 13.5 s (18.4 s), 16.5 s (18.2 s) |
| `pairteardown` tier2 | 13.2 s (15.2 s), 8.3 s (9.1 s) | 55.7 s (57.1 s), 5.66 s (6.7 s) |
| `boardcli` tier0 | 0.45 s (2.9 s), 1.05 s (2.9 s) | 0.37 s (1.5 s), 0.37 s (1.2 s) |
| `boardcli` tier1 | 29.8 s (36.9 s), 18.3 s (24.0 s) | 5.47 s (11.4 s), 6.38 s (11.9 s) |

The scenario tests themselves:

| Test | Before | After |
|---|---|---|
| `TestRun_TeardownScenario`, then the slowest of its three successors | 12.0 s, 6.9 s | 19.3 s, 3.3 s |
| `TestBoardServeScenario`, then `TestBoardOpen_StartsTheServerFromThePrimeAndReusesIt` | 26.9 s, 16.7 s | 4.1 s, 5.2 s |

The 19.3 s figure comes from the 55.7 s tier2 run.
In that run, the hand-removed-worktree step took 15.2 s against 0.65 to 0.87 s in every other run, and the same run's `TestReadRunPulled` took 29 s.
The change touches no tier1 test of `pairteardown`, so its tier1 figures show only the host's spread.

## Design decisions

- The serve step left the tier1 test instead of getting a shorter lock wait there.
  The wait is a production constant of a separate process, and its answer is a mapping that a tier0 test reaches through `runServe`.
- `pairteardown`'s tier2 tests stay serial within each test.
  Steps on one tmux server cannot run in parallel, since the last step asserts that the server goes with its last session.
  Parallelism comes from giving each test its own hub instead.
- The removal steps make two tests rather than one.
  This takes one more hub copy and halves the longest serial chain.

## Merge danger

**Door:** two-way
**Blast radius:** tests

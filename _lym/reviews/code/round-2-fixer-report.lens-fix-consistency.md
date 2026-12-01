```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F1 change set agrees with its surroundings (fix-consistency lens).

1. **MEDIUM**: `internal/farmlisten/run_test.go` (`connectFarm` and the rows over it), the twin of the removed `socketFarm` and `scriptedFarm`, was left as it was.
   `connectFarm` is still a hand-written farm end: it calls `farmwire.Handshake(..., farmwire.RoleFarm, ...)` at line 32 and sends a made-up `Hello` with `BuildID: "build-1"`.
   This branch added rows over it. `git diff main HEAD` shows `AQueueReportIsRecordedUntilTheFarmLeaves`, which also hand-writes the server's `farmwire.QueueReport`, and `ASecondFarmIsClosedAndRecordedAsRefused`.
   That is the "farmserve's end in farmlisten" stand-in the finding's summary names, and `PATTERN-test-stand-ins` says "No change adds a stand-in this rule forbids."
   Both rows have a real route through `farmkit` with built servers: a real queued lease for the queue report, and a second installed server for the refusal.
   The older `ARunReaches`-style coverage in the new `socket_integration_linux_test.go` shows the means exist.

2. **LOW**: `internal/gatecli/run.go:640-641` and `internal/gatecli/farmroute.go:152-155`, the `execution.farmTree` seam, now has no user.
   The rewritten route test was its only setter, and a grep finds only the declaration and the nil check.
   The field, its comment "nil sends the call's worktree" and the branch are dead and should go.

3. **LOW**: `internal/farmlisten/state.go`, file header, is stale after `DownReason` moved in.
   It still lists only "the listener's files, its state record with the token digest it holds, and the probe of whether a listener runs".

4. **LOW**: `docs/overview.md`, around lines 2165-2179, describes the test kits one by one and has no line for the new `internal/testkit/farmkit`.

Note, outside the change set: `internal/farmserve/serve_test.go` (`caller`, `sendsCandidates`) still hand-scripts the listener's end in `farmserve`. The file is unchanged from `main`, so it predates this branch; the fixer-report may want to say it was left.

Tool calls:
1. grep for handshake roles, a diff stat of other farm test files, kit mentions in docs and `farmTree` uses: my context did not hold the other test files' contents or the docs.
2. diff of `run_test.go` against `main`, a span of `serve_test.go`, and greps of the isolation pattern and `farmserve` doc: needed to tell which stand-ins this branch added.

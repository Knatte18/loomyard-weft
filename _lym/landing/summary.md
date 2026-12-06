# Split the pairteardown and boardcli single scenario tests

`internal/pairteardown`'s tier2 `TestRun_TeardownScenario` and `internal/boardcli`'s tier1 `TestBoardServeScenario` each ran one long serial scenario.
The scenarios held most of their packages' test time: the teardown scenario added a hub pair per step, and the serve scenario waited out the server's lock wait on its `serve` call.
Both are split into a few broad tests, and what needs no live rig now runs at tier0.
The behaviours the old tests pinned stay covered, at the cheapest tier that shows them.

## pairteardown

- `finalizeDone` is split out of `childLanded` in `claim.go`.
  It reads a worktree's status history for a Finalize with outcome Done, so a tier0 test can reach it through a location with no worktree.
- `claim_test.go` pins at tier0 the reads the old scenario's board-claim steps only exercised:
  the status history read through `finalizeDone`, and batten's seed and status reads.
- The tier2 scenario is now three tests that run in parallel over their own hubs.
  The refusal steps share one pair, and the removal steps run as two tests.
  One removal step keeps the real board write.

## boardcli

- `runServe` is split out of the `serve` verb in `serveopen.go`.
  It maps a server that already holds the hub's lock to an `ok` envelope with `running: true` and exit code 0.
  `serveopts_test.go` pins that answer at tier0 with a short lock wait, in place of the tier1 `serve` call beside a running server.
- The tier1 test is now `TestBoardOpen_StartsTheServerFromThePrimeAndReusesIt`.
  It keeps the real start and reuse of the detached server through two `open` calls, over a copied hub template instead of a new hub.
  The second `open` now also checks that it reports the running server's address.

## Docs

The test-time remeasure study's outcome and its entry in `docs/research/README.md` record both splits.

## To check by hand

- No before and after timings were taken for this change, and none is claimed; the speedup is unmeasured.
  Run `lym gate test --wait --no-carry --host local --tier <n> ./<pkg> -- -count=1 -v` twice per tier on `main` and on this branch for `internal/pairteardown` (tier0, tier2) and `internal/boardcli` (tier0, tier1), and compare.

## Merge danger

**Door:** two-way
**Blast radius:** tests

# Fold preflightshed's hub tests into one flow over one hub

The integration tests of `internal/preflightshed` built four fixture hubs:
one each for the scenario test and the stale-stamp test, and one per subtest of the reconcile-failure test.
`TestPreflight_Scenario` now builds one hub with two pairs and runs their rules as ordered steps on it.
A failed step ends the flow.
The aim is to cut the processes and git calls these tests start.

Counts for the package's integration test suite:

| | processes | git calls | top-level tests |
|---|---|---|---|
| before | 225 | 225 | 10 |
| after | 168 | 168 | 8 |

The before figures are the package's recorded baseline, and the after figures come from one run on the branch tip,
where all 38 tests and subtests passed.
No production code changes.

## Design decisions

- The two reconcile-failure steps, a held hub lock and an unparseable config in another pair, run first.
  Each one asserts that no build stamp is written, and a fresh hub has none.
  Each step undoes the fault it made: it releases the lock, or reverts the broken config commit.
  The stale-stamp step runs next and writes the stamp.
  The untracked-file step runs last, since it dirties the prime worktree.
- The hub-backed cancelled-context step is dropped.
  The producer returns on a cancelled context before it reconciles or runs any check,
  and `TestCall_CancelledAtEntryReturnsErrorNotStuck` already covers this over a temporary directory, with no hub.
- The separate "all preconditions pass" step is dropped.
  Earlier steps and the final re-run of the untracked-file step still assert `Done` on a clean hub.
- The saving is limited by how few setups the package had: four hubs, now one.

## Merge danger

**Door:** two-way
**Blast radius:** tests

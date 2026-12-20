# Fold preflightshed's hub tests into one flow over one hub

The integration tests of `internal/preflightshed` built four fixture hubs:
one each for the scenario test and the stale-stamp test, and one per subtest of the reconcile-failure test.
`TestPreflight_Scenario` now builds one hub with two pairs and runs every one of those rules as an ordered step on it.
A failed step ends the flow.

Processes and git calls the package's integration suite starts, measured on the same farm machine:

| | processes | git calls | top-level tests |
|---|---|---|---|
| before | 225 | 225 | 10 |
| after | 170 | 170 | 8 |

The before figures are the package's recorded baseline, and the after figures come from one run on the branch tip, where all 39 tests and subtests passed.
No production code changes.

## Design decisions

- The two reconcile-failure steps, a held hub lock and an unparseable config in another pair, run first.
  Each one asserts that no build stamp is written, and a fresh hub has none.
  Each step undoes the fault it made: it releases the lock, or reverts the broken config commit.
  The stale-stamp step runs next and writes the stamp.
  Then come the clean step, and last the untracked-file step, which dirties the prime worktree.
- The hub-backed cancelled-context step is dropped.
  The producer returns on a cancelled context before it reconciles or runs any check,
  and `TestCall_CancelledAtEntryReturnsErrorNotStuck` already pins that over a temporary directory, with no hub.
- The fold sheds less than in packages that built a hub per row, because this package built only four.
  The remaining cost is the one hub and its two pairs.

## Merge danger

**Door:** two-way
**Blast radius:** tests

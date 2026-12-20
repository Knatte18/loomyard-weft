# Cut the dobby's and batten's narrow tests down to rows and broad flows

The tests of `internal/dobbyengine`, `internal/battencli` and `internal/battenshed` had many narrow cases
that proved a rule only by driving a whole pass, verb or loop.
This applies the method used on the fabric engine:
each such rule is now a pure function with a table test,
each package has a shared rig and a few broad flows,
and the narrow tests those cover are deleted.
Production behaviour is meant to be unchanged.

## What changes in the code

- Decisions move into unexported pure functions in their own package, mostly in new `*rules.go` files;
  the old call sites read, ask the function and act.
- The loop's lock wait on a fresh start becomes a `Deps` field beside `ReexecLockWait`.
  Zero still waits `lock.ProbeGrace`, and only tests set it.
- Test support collapses into `rig_test.go` in `internal/dobbyengine` and `internal/battenshed`,
  and into `flowrig_integration_test.go` plus a `tier0` `rig_test.go` in `internal/battencli`.
- The `no-fake-other-modules` study and its index entry record that the fakes of the deleted tests are gone.
  The kept `tier0` flows still use standing fakes.

No rule moves to a core package: the two engines make no git call, so a core package would buy no faster tier.

## Figures

Test lines are those of each package's `_test.go` files; test counts are top-level tests.

| Package | Test lines | Tests | `tier1` git calls |
|---|---|---|---|
| `internal/dobbyengine` | 22407 → 23174 | 144 → 137 | 0 → no `tier1` test left |
| `internal/battencli` | 21415 → 20802 | 191 → 165 | 5462 → 4232 |
| `internal/battenshed` | 8763 → 6510 | 114 → 48 | 0 → 0 |

`internal/dobbyengine` has more test lines than before: the new tables and rig outweigh what was deleted.

The `battencli` git-call figure after the change comes from `lym gate test --tier tier1 ./internal/battencli`,
an unfiltered run of the whole package (call `1797750570823438718-3893870`): 1225 tests discovered, 1225 passed.
Hub copies made by the `battencli` tests, counted in the source with one per table row, go from 19 to 18.

## To check by hand

- Commit messages carry `Loosened-Check:` lines for assertions dropped from `internal/dobbyengine` tests,
  such as those of `tidy_test.go`.
  Check that no dropped assertion is missing from them.
- Check that `TestBattenCLI_ActsOnEachMovedRule` in `internal/battencli/wiring_test.go`
  holds the hub-slot read, including a run another machine owns, and the failed catch-up refusals with no reconcile.
- Check that `TestInnerRunFlow_SpawnsRunsHaltsAwaitsAndEnds` in `internal/battenshed/innerrunflow_test.go`
  fails if a stale done-seen marker is left in place while the child is not done.
- Check that `TestNoticeFlow_StateChangesHandBacksAndHolds` in the same file
  fails without the live arbiter and tackler holds on the state-change notice.
- The deletions were checked by sample, not test by test, and the rows of the new tables
  were not matched against every deleted test's cases, so some rule may be left untested.

## Merge danger

**Door:** two-way
**Blast radius:** runs

```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the round 1 plan fixes.

Unchecked findings: none. F7 and F9 have no set behind them. F2, F4, F6 and F8 were checked from context only.

1. **BLOCKING** — `_lym/plan/11-reedengine-redundancy-cut.md`, new step 4 (the search and its "finds today" list).
   The search misses four tier0 files whose tests drive verbs through `fakeTmux` via helpers defined in other files, so F1's premise still holds for them.
   - `attachplan_test.go:48` uses `newAttachTestEngine` (`TestAttachArgv_SelectionAndSizeWarningByOtherClients`).
   - `directory_test.go:29` uses `newRepairTestEngine` (`TestDirectory_MapsEachStrandToItsRow`).
   - `panememory_test.go:87` uses `launchFake` (`TestLaunchStrandLocked_APaneThatCannotBeCapped`).
   - `serverlock_test.go:36` uses `reviveTestEngine` (`TestEnsureServerAndSession_HoldsTheServerLockFromItsSessionCheckThroughItsSpawn`).

   The fix is to add `newAttachTestEngine\|newRepairTestEngine\|launchFake\|reviveTestEngine` to the grep and these four files to the list.

2. **MEDIUM** — same step, "that drives tmux through a fake" against "For every other test".
   - The heading limits the step to fake-driven tests, but "read every `^func Test` of each hit … For every other test" also takes in non-fake tests in the hit files. Examples are `TestWithOpLock_PathIsUnderDotLym`, `TestWithOpLock_SerializesConcurrentCalls` and `TestServerBootEnv_ExcludesTraceID`. These drive no verb, so "the family test of the verb it drives" names nothing for them.
   - The same kind of test in a non-hit file, such as `state_test.go` or `config_test.go`, is left alone.
   - The acceptance criterion's tier0 set admits neither kind. The card should say which of the two it covers.

No other set gaps:
- The per-file test lists in cards 7 to 10 match the `^func Test` search.
- I found no citation of a deleted reed test file outside the two packages, apart from dated `docs/research` records and other packages' own same-named files.
- reedcli's only kept-file citation of a deleted file is `smoke_test.go:78`, which card 14 now rewrites.

Tool calls (no throwaway repository created):
1. Grep of the non-hit tier0 reedengine files for fake-engine helper names. My context had only the string search, not the helpers' callers.
2. Grep of `cmd`, `internal`, `pattern` and `docs` outside the two packages for deleted test file names. My context covered only the two packages.
3. Grep of reedcli test files and `cli_tmux_test.go` for deleted file names, to rerun F3's search for card 19.

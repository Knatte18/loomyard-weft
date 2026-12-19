```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims check of the fixer's added or rewritten sentences against the code.

1. **MEDIUM**: card 11 step 4, "Find them with `grep -l 'installFakeTmux\|installIfAbsentTmux\|execHook'`" and "the search finds today".
   The search misses tier0 files that drive the fake through helpers defined in other files: `attachplan_test.go` (`newAttachTestEngine`), `directory_test.go` (`newRepairTestEngine`), `panememory_test.go` (`launchFake`) and `serverlock_test.go` (`reviveTestEngine`).
   Their fake-driven tests would stay outside the admitted set, so F1's premise remains open for them.
   Adding `fakeTmux\|newAttachTestEngine\|newRepairTestEngine\|reviveTestEngine\|launchFake` to the grep, and the four files to the list, closes it.

2. **MEDIUM**: card 11 step 7 and card 19 step 6, "A test newly listed under no coverage failed its own run, often over a deleted helper".
   "Listed under no coverage" is not only failure. `internal/testcover/verdict.go:12-16` also gives the reasons `skipped`, `out of process`, `unclassifiable call` and `no blocks`, and card 11's moved and trimmed tests can change to any of them.
   A deleted helper that is still referenced breaks the package's test build. That gives a package error, not a per-test no-coverage entry.
   The sentence came from the reviewer's proposed fix.

3. **MEDIUM**: card 11 step 7, "The proof that no deleted test was the only holder of a rule is that each report-driven deletion came from the first run's `Removable` set".
   Step 4 now deletes tests "whatever the report says", so this proof does not cover them.
   Those deletions can also remove the tests that covered a step-2 `Removable` test's blocks, because the set was judged with them present.
   The sentence should say that step 4's deletions rest on the named row or subtest, as the overview says for D7 deletions. It should not claim the `Removable` set proves every deletion.

4. **LOW**: `00-overview.md`, "card 19 only deletes tier0 tests".
   Card 19 step 3 also deletes `smoke_lifecycle_windows_test.go` and `smoke_switchseed_test.go`, which hold smoke tests and not tier0 tests. "Card 19 adds no tier0 test" would be true.

5. **LOW**: card 11 step 4, "Move it into card 1's family test of the verb it drives, per the overview's family map".
   The family map places only the few tests D5 leaves open. It gives no family for most of these tests, several of which drive no verb (for example `TestTmuxExecRetriesEAGAIN` and `TestTmuxFloor`).

The other added claims I checked hold: the per-file test lists in cards 7 to 10, the `scrubProbeEnv` and `attachedSession` reasons in card 6, `PrimeName`'s empty result, the orphan step order, the `pwshBinaryPath` comment, and the list of kept files citing deleted files.

Extra tool calls (3), no throwaway repositories created:
- `grep` over selected `_test.go` files for fake use, plus `Reason` in `verdict.go`: my context lacked the files that call other files' fake helpers and the reason constants.
- `grep -l` for the fake-helper names across test files, plus `barstate_test.go`: to confirm which files the card's grep misses.

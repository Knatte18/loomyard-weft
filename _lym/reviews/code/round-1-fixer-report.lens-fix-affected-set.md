```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the searches for the set-shaped findings (F4, F5, F6, F8 and F1's removed rows and symbols).

Findings left unchecked: none of the set-shaped ones. F1's set (every live-driven decision) was checked only for stale references to what the fix moved or removed, not searched again across the package.

**1. LOW: F4's twin comment still says the test builds nothing**
- **Changed text:** the new weight doc in `internal/gatecli/heavytree_test.go`: "The first of the farm server tests in a binary still compiles the farm server under that weight."
- **Problem:** `internal/gatecli/pair_integration_linux_test.go:507` still reads "No farm server answers the pairings, so the test's processes build nothing."
- **Evidence:** line 514 of the same test calls `lymbin.BuildFarm(t)` under the `lightTreeUnits` hold at line 508. This is the claim F4 disproved, and F4's `fix` key names `:508-515`.

The other searches found nothing:
- **F5:** no "one unit" comment is left at a two-unit hold.
- **F6:** every `lightTreeUnits` hold is a detached-run rig or test, a runner test, or a farm server or pairing test, as the doc lists.
- **F8:** the slug is gone from `docs`.
- **F1:** nothing still refers to the removed fields or rows.

Outside my lens: the "To check by hand" bullet in `_lym/landing/summary.md` ("every test is under 30 s") holds only for the keyed runs on `69860393c`. The new final-code runs show non-upkeep tests at 30 to 41 s.

Tool calls (4):
1. Grep for unit-count wording in the tests, the study and the summary: my context did not show every site.
2. Grep for the `lightTreeUnits` holds, `BuildFarm` callers and rig constructors: I had not read the pair, detach and farm test bodies.
3. Grep for the slug and the removed rows' names: needed to see references outside the files I had read.
4. Grep of the attempt test file's comments and the farm test names: needed its post-edit header and the live test list.

I created no throwaway repositories.

```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions.** These are the goal points under `## Goal`. The record has no `Added after Discussion` entries.
- **G1:** cut the pull, hubpull, replay, bolt, reconcile and related tests in `internal/fabricengine` and `internal/fabriccore` until that part's net is negative.
- **G2:** apply the rule while cutting: keep a test only where it alone guards a rule at the lowest tier, and delete duplicates and same-rule tests at several tiers.
- **G3:** check each "To check by hand" item that `07b2df8e6` gave up. Each one keeps a guard at the lowest tier, or its drop stays stated in the cut's change description.

**Changes, and the decision each traces to:**
- **C1** `pull_integration_test.go`: deletes `TestPull_EmptyIndexNoDrift`, the origin marker-change subtest, the all-empty replay subtest and `TestPull_RecordsStoreWithNoNamespacedFetchRefspecFails`, and updates the header and doc lines. Traces to G1 and G2; the header and doc edits are forced.
- **C2** `codetipsettle_integration_test.go`: adds the `Pull` row and its header and doc wording. Traces to G2, folding a test into its existing table. Forced by C1's deletion of the refspec test.
- **C3** `parenttips_integration_test.go`: removes the record-kind loop. Traces to G1 and G2.
- **C4** `hubpull_integration_test.go`: removes the second up-to-date run, renames the test and edits the header. Traces to G1 and G2; the rename and header edit are forced.
- **C5** `boltpullfirst_integration_test.go`: removes the seed-restore row and turns the one-row table into a plain subtest, with the subtest renamed. Traces to G1 and G2; the flattening and rename are forced by the row removal.
- **C6** `boltreplayers_integration_test.go`: removes the no-replayer cherry-pick subtest. Traces to G1 and G2.

No change is unrequested scope, and no commit carries a `Pattern-Departure:` trailer.

**Decisions, and the changes that build each:**
- **G1:** C1, C3, C4, C5 and C6, but only in part. No change touches a reconcile test file or any `internal/fabriccore` test (findings F1 and F2).
- **G2:** C1 through C6, applied to pull, hub-pull and Bolt tests only.
- **G3:** no code change. It is built in `_lym/landing/summary.md`, "Assertions the earlier part gave up", which misses some items (finding F3).

**Findings:**

F1
- severity: MEDIUM
- class: scope
- location: `internal/fabricengine` (whole diff) against G1
- summary: The net is negative under only one of the two measures the entry quotes.
  - Under `07b2df8e6`'s own numstat it is about -30: +162 plus this diff's -192.
  - Under the part's whole review range it is about +132: +324 plus -192.
  - The entry's `Seen` section gives +324 as the measure of the open BLOCKING finding.
  - The change description itself admits "the sum is +131, still positive".
  - Which measure "that part's net" means is for the parent to rule. Under the review-range reading, G1 is not built.
- evidence:
  - `_lym/discussion/decision-record.md:7` and `:12`
  - `_lym/landing/summary.md:17`
  - `git diff --numstat be3f23f2..HEAD`: 44 added, 236 deleted

F2
- severity: MEDIUM
- class: scope
- location: `internal/fabricengine/*reconcile*_test.go`, `internal/fabriccore/*_test.go` against G1 and G2
- summary: The entry names reconcile tests and `internal/fabriccore` tests among those to cut, but the diff touches neither.
  - The change description never says the reconcile test files were checked whole for duplicates, which `07b2df8e6` had flagged as not yet done.
  - So its claim that "every remaining test is the only pin of something" has no trace for those files.
- evidence:
  - `_lym/discussion/decision-record.md:17-18`
  - `git show -s 07b2df8e6`, "To check by hand", first item
  - `_lym/landing/summary.md:18`
  - the diff's file list holds only six engine files, none of them a reconcile file

F3
- severity: MEDIUM
- class: scope
- location: `_lym/landing/summary.md`, "Assertions the earlier part gave up, checked again", against G3
- summary: The section does not answer every item of `07b2df8e6`'s "To check by hand" list.
  - For the unbound-hub reconcile item, it drops the sub-clause "no pair result carries a binding detail".
  - It has no entry for the moved `TestBoltReplayByEntry` cases. Those assert tags, board files and logs in place of the replay outcome's lists, which were given up.
  - It has no entry for the first item: the net growth, and the reconcile files not checked whole.
- evidence:
  - `git show -s 07b2df8e6`: "To check by hand" bullets for reconcile on an unbound hub and for the moved `TestBoltReplayByEntry` cases
  - `_lym/landing/summary.md:44-61`

Tool calls: none; the inherited context held everything this lens needed.

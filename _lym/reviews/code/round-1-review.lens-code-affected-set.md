```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I found what calls, reads or asserts it and checked whether the diff left it right.

## What each change affects, covered or not

1. **New package `internal/loomcore`.**
   - `docs/overview.md`: covered, the package line was added.
   - `doc.go` states a rule other code must follow: it imports only the standard library and does no I/O.
   - `pattern/PATTERN-leaf-packages.md`: **not covered**. Every other package with that kind of rule is listed there (`stopclass`, `runfsm`, `fabriccore`), and `loomcore` is not.
   - No guard test enforces the rule: **not covered**. `stopclass` has one in `internal/stopclass/leaf_enforcement_test.go`.
   - `PATTERN-refusal-way-forward` binds `internal/loom*` packages, so `loomcore` falls under it. `TestDisagreeingSeedRefusal` is a test for one refusal, which that rule forbids: **not covered** (finding 2).
2. **`HeadAheadWording` and `AheadCommit`, newly exported from landingshed.**
   - Callers: `headAheadReason` and `parentmerge_test`. `PATTERN-test-only-code` holds, since the production path reaches the function. Covered.
3. **`decisionReceivers` moved from `decision.go` to `projectrecord.go`.**
   - Its caller is in the same package.
   - `TestBeamHub_DecisionSeamsAndTheProjectRecordCommit` (`projectrecord_integration_test.go:83-114`) still asserts it. Covered.
4. **`disagreeingSeedRefusal` replaced by `loomcore.DisagreeingSeedRefusal`.**
   - A search finds no reference left in code or docs. The wrong-parent seed step of the bad-reed flow still asserts the message. Covered.
5. **runpusher: `droppedRefusal` now takes a string; `blocker` gained an `elsewhere` field.**
   - Every caller is inside `parent.go`, and all were updated. Covered.
6. **landingshed and loomcli decision wrappers** (`decideQueueAction`, `leadFacts`, `chainFacts`, `markRecords`, `OldestHeldRecords`, `PeerRecipe`, `ProducerRow`, `StoredRecordStartRefusal`, `NewestReplacedRecordCommit`).
   - Each has its only caller in the wrapper the diff changed. Covered.
7. **Renamed and deleted tests:** `TestLoomPreBootstrapPair` and `TestLoomFailedReedUpRefuses` became `TestLoomVerbsOverABadReedPair`; `TestFinalizeQueue_LeavesOutAMember` was deleted.
   - Comments in `smoke_test.go:16` and `resumerefusal_integration_test.go:3` still name the old tests: **not covered**.
   - The doc comment at `runshub_helper_test.go:23` still describes the deleted leave-out test: **not covered**.
   - The `docs/research` and `docs/benchmarks` tables are measurement reports, which are exempt.
8. **The finalize queue tests stopped using `newRunsFixture`.**
   - `runsHubStartStates` (`runshub_helper_test.go:29-44`) still lists start states that only the deleted or rewritten tests copied: **not covered**.
9. **`registerBootstrapTeardown` was split into `registerHubTeardown` and `registerPairTeardown`.**
   - Its remaining callers (`integration_parkedresume_test.go:56`, `smoke_driverstrand_test.go:197`) still own a hub each, which matches its new doc comment. Covered.
10. **`recordsPathspecStatus` moved to `smoke_helpers_test.go`.**
    - Its user `bootstrapheal_integration_test.go` is in the same package. Covered.
11. **Commit trailers.**
    - No `Pattern-Departure` trailer, and no PATTERN changes are declared.
    - `2f48ed762` fixes code that `682296043`, in the same range, introduced. The base had no bug there, so no `Root-Cause` trailer is owed. Covered.

## Findings

1. **MEDIUM, consistency.** `internal/loomcore/doc.go:2-4`.
   - **Summary:** the package's closed import set and its no-I/O rule are written only as a `doc.go` paragraph. They have no entry in `pattern/PATTERN-leaf-packages.md` and no enforcement test.
   - **Evidence:** `PATTERN-code-conventions.md:7` says a rule other code must follow is a PATTERN entry, never a `doc.go` paragraph. `PATTERN-leaf-packages.md:176-187` lists `stopclass` and `runfsm`, which follow the same no-I/O pattern. `internal/stopclass/leaf_enforcement_test.go` is the enforcement test the other leaves have.
2. **MEDIUM, consistency.** `internal/loomcore/disagreeingseed_test.go:182`.
   - **Summary:** this test covers a single loom refusal, which the rule for refusals forbids ("never one test per refusal").
   - **Evidence:** `pattern/PATTERN-refusal-way-forward.md:3` binds `internal/loom*`, and `:9` forbids a test per refusal. The step "step refuses a seed of the wrong parent with the unseeded kind and a way forward" in `smoke_prebootstrap_integration_test.go` already asserts the same message broadly.
3. **LOW, consistency.** `internal/loomcli/resumerefusal_integration_test.go:3`.
   - **Summary:** the comment names `TestLoomFailedReedUpRefuses`, which the diff renamed to `TestLoomVerbsOverABadReedPair`.
   - **Evidence:** search result at that line; the rename is in diff part 15.
4. **LOW, consistency.** `internal/loomcli/smoke_test.go:16`.
   - **Summary:** the comment names `TestLoomPreBootstrapPair`, which the diff folded into `TestLoomVerbsOverABadReedPair`.
   - **Evidence:** search result at that line.
5. **LOW, consistency.** `internal/loomcli/runshub_helper_test.go:23-44`.
   - **Summary:** two parts of this file describe tests that no longer exist.
     - The doc comment on `leftOutMemberSlugs` still describes "the leave-out batch test", which the diff deleted. The list is now only a pool of run names for `TestParentPush_PlainRunsOnThePrime`.
     - `runsHubStartStates` keeps start states no test copies any more. Only three call sites remain: `true` with one–four, `true` with `slugs...`, and `false` with one and two.
   - **Evidence:** search results showing the three `newRunsFixture` call sites, and the comment line.

## Tool calls

1. Searched for stale test names, the deleted `disagreeingSeedRefusal` and `leftOutMemberSlugs` references, `newRunsFixture` call sites and leaf guard files. My context had the diff but not a search of the whole tree for the members those changes affect.
2. Searched for the `stopclass` leaf enforcement test and the `PATTERN-leaf-packages` index line, to learn how the other leaf packages are enforced, which my context did not show.

I created no throwaway repository.

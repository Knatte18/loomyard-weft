---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The code change is as proposed. Two parts of the test change differ. (1) The fix asks for iota at figure(1) and also asks to keep the hour-65 run in iota's row; both cannot hold with that run's cost of 1, so the hour-30 run costs 1, the hour-65 run costs 2, and iota wants figure(3). (2) storeSketch, the no-stamp wrapper, now files at hour 20 instead of 50, since the rows that use it land their parts at hours 40 and 41, before a filing at hour 50, which the new bound would drop."
---

# Round 2 fixer-report

## Changes

- **F1** (commit `0ad12a929`, `internal/reportengine/raddle.go`, `internal/reportengine/raddle_test.go`): fixed differently, as the reason above says.
  - `storedSketch` gains `filed`, the committer time of the first-parent board commit that added its store.json.
  - `listStoredSketches` keeps an `unfiled` map from each Sketch to its store whose adding commit the newest-first walk has not met yet. A tip store starts there, and so does each removed store when its deleting commit is met.
    A commit that holds the store.json while its first parent does not sets that store's `filed` and clears the entry.
    A rewrite sets nothing, and a root commit is skipped, so its store keeps a zero time.
  - `ComputeRaddle` builds `filedByPart` from `store.filed`, and `raddleRow` calls `runsOfStore` with `store.filed`.
    `runsOfStore` keeps its rule that a zero time is earlier than every other.
    The doc comments of `storedSketch`, `ComputeRaddle`, `listStoredSketches`, `raddleRow` and `runsOfStore` now describe the filing commit instead of the created stamp.
  - Test changes:
    - `storeSketchCreated` takes the hour of the store commit.
    - The row `EachStoreOfAReusedPartSlugCountsOnlyItsOwnRuns` now has iota created at(10) and filed at hour 12, with p1 runs at hour 30 (cost 1) and hour 65 (cost 2), after the prune at hour 60.
    - kappa is created at(5) and filed at hour 70, with p1 landing at hour 80 (cost 6).
    - The row wants iota at 3 and kappa at 6, both with Unlanded empty.
  - Red-check: I put `entry.Created` back in place of `store.filed` at both sites and ran `lym gate test --tier 0 ./internal/reportengine -- -run 'TestComputeRaddle/EachStoreOfAReusedPartSlugCountsOnlyItsOwnRuns'`.
    The row failed with iota ActualUSD 9 against 3, kappa ActualUSD nil against 6, and kappa Unlanded `[p1]`.
    I restored the code; `git diff` and `git status` were empty afterwards.
  - Gate: `lym gate test ./internal/reportengine` passed 215 of 215.
  - The review left one fact unverified: that a part's archive tag is committed after the board commit that filed its store.
    `FileRaddle` (`internal/boardengine/raddlefile.go:84-97`) files the parts as drafts and writes the store after board.json is saved, so a part needs a release before any run.
    I did not trace how the board sync batches the store write into a commit.
    Clock skew between machines remains unaddressed, as the review says.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings; no set left unchecked.
- fix-proposal: no findings. It named two cases, which I left as they are. One is a prune and a new filing of one Sketch in one board commit, which hides the old store; that predates this fix. The other is a replayed push that moves a store's filing time later; it is near the clock-skew caveat the review already names. Neither is a finding.

## Disputed

None.

## Deferred

None.

## Rulings

None. F2 is decision-class and held by the parent; no ruling on it reached this round.

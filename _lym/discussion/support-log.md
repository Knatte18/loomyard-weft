# Support log — test-cut-reed

## Interview

The session ran autonomously, with no advisors, so no operator answered.
Every pick below is an auto-pick and is recorded in the question ledger.

### Turn 1 — exploration

- The board entry, the `test-cut` project and the sibling `test-cut-shuttle` entry carry the same method text.
  No `Decision for test-cut-reed:` note exists.
- `lym loom peers` lists no peer whose changed paths, record or plan names `internal/reedengine` or `internal/reedcli`.
- Four explore subagents reported on:
  - reedengine's tests: 23,795 test lines against 13,808 production lines, every tier2 file with a real-tmux twin of a tier0 `fakeTmux` test, and most rules already pure `plan*` functions with tables;
  - reedcli's tests: 8,214 test lines against 4,113 production lines, tier1 window tests over `hubforge`, tier2 smokes, and pure validators;
  - fabric's method and how its figures were measured;
  - reed tests in other packages, the guards citing reed test paths, the cost baselines and recent commits.
- `lym gate report` `package_costs` gave the figures D8 records.
  reedengine's tier1 git calls are 0, so tier1 alone would show no change for it.
- `internal/testkit/tmuxrec` replays recorded tmux through `reedengine.NewOver` and holds four scenarios.

### Turn 2 — design questions, auto-picked

1. Core package or in-package pure functions?
   Recommended: in-package (D1).
   Alternatives: a `reedcore` like `fabriccore`.
2. Which tier carries the broad flows?
   Recommended: tier2 over real tmux for the engine and CLI families, with one tier1 window flow in reedcli (D5, D6).
   Alternative: tier0 replays over new `tmuxrec` recordings.
3. Which figures does the change description report?
   Recommended: test lines, tier1 git calls, and the tier2 counts (D8).
4. Which past-fault tests survive?
   Recommended: only the critical ones, by the test-economy rule, as rows or subtests (D7).
5. What happens to the tier3 tests?
   Recommended: keep the codeword-recall test, and fold crash recovery into the recovery flow, since it needs no LLM (D6).

### Turn 3 — lens review

All six forks returned a report; each is saved beside this log as `support-log.lens-<lens>.md`.
Duplicates across lenses are merged into one line.

- existing-paths BLOCKING, debug-log prune under a key registered before boot: fixed. D4 now has subtests that assert on reed's own server start, logs or recovery register after the first boot.
- existing-paths, bound-breaker and walkthrough, the tier1 flow calling a helper that registers tmux: fixed. D4 splits the reedcli rig into a hub start and a hub-and-server start, and an acceptance bullet pins it.
- interactions and walkthrough, stale state and retiring both kept by D6 and deleted by D7: fixed. D6 keeps the CLI restore and the status field, and D7 deletes only the rule cases, each named.
- interactions, a shared server under attached-client subtests: fixed. In D4, a subtest that attaches or reads every client takes its own key.
- walkthrough, down and teardown subtests on a shared hub server: fixed. In D4, such a subtest takes its own hub and key.
- walkthrough, `t.Setenv` under a parallel family test: fixed. D5 moves process-global subtests into one serial test per family.
- interactions, `TestDisplayMessageDoesNotErrorForAnAbsentSession` dropped by the three-test list: fixed. D5 keeps every contract test that pins a wire behaviour `doc.go` lists.
- interactions, the "no new test function" criterion excluding D5's and D6's tier0 tests: fixed. The criterion lists them.
- interactions, the tented refusal has no sentinel: fixed. D3's table asserts refused or allowed, and no sentinel is added.
- bound-breaker, extraction changing tmux call sequences that tmuxrec replays answer: fixed. D2 keeps the sequences, and an acceptance bullet names the tmuxrec replay as the check.
- walkthrough, decisions whose reads depend on earlier decisions: fixed. D2 allows staged pure functions and drops `reviveDueLocked`'s trivial table.
- bound-breaker, walkthrough and leanness, D8's freshness proof: fixed. D8 names an uncached single-package run, and ties each figure to the run's own `tier_runs` entry.
- walkthrough, the before table mixing baseline and latest figures: fixed. Both before and after now use `latest`.
- existing-paths, `//testtiming:keep` reasons lost on deletion: fixed in D7. The redundancy report is declared out of scope as a dated generated report.
- existing-paths, the webstercli comment citing `cli_integration_test.go`: fixed. D6 keeps the CLI flow at that path, and a review bullet covers the comment.
- bound-breaker, the D4 "unused helpers" wording against D7: fixed.
- bound-breaker, the remove-last-strand deletion resting on a test D5 might fold: fixed. D5 keeps the sole-strand removal as a family-1 subtest, and D7 states that the psmux run is given up.
- bound-breaker and walkthrough, `TestSmokeSwitchDeclinesStencilSeedPass` placed nowhere: fixed. D7 deletes it as a non-critical past-fault pin.
- board-scope, the Scope claim that siblings own every other reed test: fixed. Scope now says the entry touches only the two packages.
- leanness 1, Auto-mode assumptions restating decisions: fixed. The merge bound moved into D5, and the section points at the ledger.
- leanness 2, 4, 5 and 6, the D1 rejected-alternative clause, the Goal tally, the D3 figure and the double tmuxrec statement: fixed.
- leanness 3, Constraints restating PATTERN-test-speed: fixed. They keep only this cut's tier points.
- leanness 7, the PATTERN-reed-panes constraint: fixed, cut. Scope Out carries the unchanged behaviour.
- leanness 8, the plan instruction under Open risks: fixed. It moved into D7.
- leanness 9, a settled risk: fixed, dropped.

## Rejected alternatives

- **A `reedcore` package.**
  Reed's rules are already reachable at tier0 in place, so it adds an import edge and a layer with no test it enables.
- **tier0 flows over new `tmuxrec` recordings.**
  Each flow would need new scenarios recorded on a real server, and the tmuxrec contract test would run them at tier2 anyway.
  Growing the recording set is a change to the stand-in kit, outside this cut's packages.
- **Converting the tier0 `fakeTmux` tests to `tmuxrec` replays.**
  That is a stand-in sweep, which the fake inventory assigns to its own task, not a test cut.
- **A builder-call cap guard like fabric's `builderbudget_test.go`.**
  The cost baselines already only move down after a landing, and a second ratchet would pin a figure the baseline holds.
- **One shared hub server for every reedcli tier2 subtest.**
  Subtests that run `down`, attach clients or assert on reed's own server start would then break their siblings or stop proving what they prove.
- **Reporting tier1 git calls only.**
  That shows nothing for reedengine, whose cost is tmux servers at tier2.

## Review rounds

### Round 1

The review's findings are fixed in the record; the round's fixer-report holds each disposition.
They supersede two Turn 3 lines:
the sole-strand removal is a family-1 subtest that also adds a strand after the removal,
and the check on unchanged call sequences is D2's per-extraction sequence tests, with the `tmuxrec` replay narrowed to the path its scenarios reach.

## Question ledger

- Auto-pick: in-package pure functions, no `reedcore` (D1). Reason: the rules are already pure in place.
- Auto-pick: tier2 flows per family, plus one tier1 window flow in reedcli (D5, D6). Reason: the real modules run there, and tmuxrec growth is out of scope.
- Auto-pick: report tier2 counts beside test lines and tier1 git calls (D8). Reason: reed's cost is tier2.
- Auto-pick: keep only the critical past-fault tests, each as a row or subtest (D7). Reason: the test-economy rule's definition of critical.
- Auto-pick: keep the tier3 codeword test, and fold crash recovery into the recovery flow (D6). Reason: crash recovery holds no `llmkit` call, so it needs no LLM.
- Auto-pick: leave `internal/reedengine/render` unchanged and only report its figures. Reason: one small tier0 file.
- Auto-pick: delete `TestSmokeSwitchDeclinesStencilSeedPass` (D7). Reason: it asserts only an empty stderr, a non-critical past-fault pin.
- Auto-pick: leave `docs/benchmarks/test-redundancy.md` as a dated generated report, not regenerated. Reason: a measurement report goes stale by design.
- No tool failed over anything outside the output files.

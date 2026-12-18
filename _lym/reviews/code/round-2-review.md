---
verdict: BLOCKING
findings:
  - id: F9
    severity: BLOCKING
    class: decision
    location: docs/research/test-git-call-sources.md:17
    summary: "The measured after figures (fabriccli 4,720, battencli 9,300) come from the 17:27 run on tree 9c7c8085e, but commit 4efe57576 (17:48) later changed what the tests run. It restored the `remove` verb run in PushAndUnwireATaskPair, which adds fabriccli git processes, and it moved the dobby readings test onto a template copy. So the study outcome, its index entry in docs/research/README.md:9 and _lym/landing/summary.md:47-52 (\"the after run on this change's final tree\") quote a figure the change made obsolete, against the record entry 'After run moves to the final tree'."
    fix: "Settle this with the run's parent, because the record's entry 'After run moves to the final tree' allows no further after runs, so the fixer cannot re-measure alone. The figure is the tier2 git_calls of internal/fabriccli and internal/battencli from `lym gate test --tier 2 --no-carry ./internal/battencli ./internal/fabriccli` (no --host), taken on the current HEAD (07b825d21 or later), which is the final tree. The target needs it because fabriccli's measured fall of 321 must stay at least 250 on the tree that lands. Choice 1: the parent allows one more after run on the final tree, and the fixer replaces 4,720 / 9,300 and the fall in docs/research/test-git-call-sources.md:17-18, docs/research/README.md:9 and _lym/landing/summary.md:49-58 with its figures. Choice 2: the parent accepts the 9c7c8085e figures, and the fixer rewords those three places to say the after run was on 9c7c8085e, before the restored `remove` run in PushAndUnwireATaskPair and the dobby readings test's template copy, which no run measured. Unverified: how many git processes the restored `remove` adds. I did not run it."
prior:
  - id: F1
    status: resolved
    answer: "Settled by the ruling: \"Accept the gap: battencli gets a before/after report with no target, as decided at #9427; task battencli-code-share-restructure carries its restructure\". The dobby readings test now copies the one-pair template for its run `pair`, and the description gives a reason, with census counts, for each heavy test that stays."
  - id: F2
    status: resolved
    answer: The fabriccli bullet of the description now states why the three scenarios keep their verb runs. Their step lists (adoptremote_integration_test.go:151-346, hubmutation_integration_test.go:42-182, addreconcile_integration_test.go:34-110) bear it out, since each run starts from a state its own step sets up.
  - id: F3
    status: resolved
    answer: PushAndUnwireATaskPair runs `remove` of the unwired pair again, on its own copy, and fails fatally on a non-zero exit (hubmutation_integration_test.go:140-143).
  - id: F4
    status: resolved
    answer: The outcome and the index entry now say that neither package's code-under-test share was restructured, and both name what battencli got.
  - id: F5
    status: resolved
    answer: The file header separates prime-move hubs from pair-move hubs, and the TestCommand_Anchor doc and the group comment say that each pair-move step copies its own hub.
  - id: F6
    status: resolved
    answer: The doc names copies of landedPairHub and says that the settling step and the owed-landing step share one copy.
  - id: F7
    status: resolved
    answer: The unsourced figures are dropped, and the three-copy rule is stated without them.
  - id: F8
    status: resolved
    answer: Both headers now say that one step copies its own hub.
---

### [BLOCKING] Measured after figures predate the final tree

**Location:** docs/research/test-git-call-sources.md:17

**Issue:** The record's entry 'After run moves to the final tree' says the after run counts only on the final change.
It was added because an earlier commit had left call 4's tree behind.
The same thing has happened again.
The after run at `2026-12-18T17:27:20+01:00` measured tree `9c7c8085e`.
At 17:48, commit `4efe57576` restored `runFabric(t, h.PrimeWorktree(), "remove", slug)` in `PushAndUnwireATaskPair`, a verb run that starts git, and moved `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn` onto a template copy.
The quoted 5,041 → 4,720 fall in the study outcome, its index entry and the change description therefore no longer measures what lands.
The description says outright that the after run was "on this change's final tree".
It discloses the battencli dobby change as unmeasured but not the fabriccli `remove` run.
Fabriccli's measured fall of 321 probably stays above the 250 bar, but no run on the final tree shows it.
Only the parent can allow another run, so the class is `decision`.

## Notes on the focus entries

- battencli's scope: the parent's ruling on F1 settles it.
  I read the description's reasons for each test that stays against the diff.
  The dobby test's template pair fits one of its five runs, and the others are added per run (dobbyruns_integration_test.go:220-237).
- fabriccli's verb runs: the step lists bear out the per-scenario reasons. See F2.
- Assertions are preserved.
  The remove scenario keeps every refusal, ledger, held-ref and teardown assertion of the base, now in subtests.
  `PushAndUnwireATaskPair` reads the warp branch from its checkout and runs `remove` again.
  No check was dropped, so no `Loosened-Check:` trailer is needed.
- Docs agree with the diff on what was restructured.
  Their figures are F9.
- Anchor, hub-mutation, merge-scenario and remove-scenario headers and docs: they now say which steps share a hub and which copy their own.

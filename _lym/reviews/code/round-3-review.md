---
verdict: BLOCKING
findings:
  - id: F1
    carries: F9
    severity: BLOCKING
    class: consistency
    location: docs/research/test-git-call-sources.md:17
    summary: "The arbiter's F9 ruling is not carried out. The study outcome (docs/research/test-git-call-sources.md:16-18), its index entry (docs/research/README.md:579) and _lym/landing/summary.md (## Measured git processes, lines 47-63) still quote fabriccli 5,041 to 4,720 and battencli 9,345 to 9,300 as the result of the change. None of them says the after run measured tree 9c7c8085e. None says that 4efe57576 then restored the `remove` run in PushAndUnwireATaskPair, which the before run also counted. summary.md:48 says the reverse: the after run was \"on this change's final tree\"."
    fix: "Apply the ruling as written (arbiter, round 2, on F9): keep the 9c7c8085e after figures and make no new after run. (1) docs/research/test-git-call-sources.md outcome, lines 16-18: after \"a tier2 fall from 5,041 git processes to 4,720\" and \"a fall from 9,345 to 9,300\", say both after figures come from a run on tree 9c7c8085e, not on the tree that lands. Say that later commits restored the `remove` run in the hub-mutation scenario's push-and-unwire step, which the before run also counted, and moved the dobby readings test onto a template copy. Say no run measured either change, so fabriccli's fall on the tree that lands is somewhat below 321. The dobby clause on line 19 already says \"which no run measured\"; merge it into that wording so the point is made once. (2) docs/research/README.md:579, the index entry's Outcome line: make the same change in the same words, on one line as the index keeps it. (3) _lym/landing/summary.md:48: replace \"the after run on this change's final tree\" with the after run on tree 9c7c8085e. Under the table, add that the restored `remove` run and the dobby test's template copy came later and that no run measured them. Change line 58, \"Its measured fall of 321 passes that half.\", to say the measured fall of 321 is for 9c7c8085e and that the fall on the tree that lands is somewhat below 321. Line 59 says the census counted \"the final tree\". The .scratch/census-fabriccli-final.jsonl file is from 17:28, before 4efe57576, so the census also ran on 9c7c8085e. Name that tree there too. Its six tests are untouched by later code changes (505b3d208 changes only comments in anchor_integration_test.go), so their counts stand. Unverified: how many git processes the restored `remove` adds, since no run measured it. So give no new figure for the fall or for the 684 total, only the direction the ruling states."
prior:
  - id: F9
    status: open
    answer: "Ruled in scope, and narrowed by the arbiter's round-2 ruling to a rewording. The rewording has not landed: HEAD 07b825d21 leaves all three places as they were at 4efe57576. Premise checked: 4efe57576 adds the `remove` run back to hubmutation_integration_test.go. The base also ran `remove` there, removed in 9c7c8085e. The dobby test copies `hubforge.Shape{Anchor: \".\", Pairs: []string{working}}`. Carried as F1."
---

### [BLOCKING] After-run figures still attributed to the tree that lands

**Location:** `docs/research/test-git-call-sources.md:17`, and `docs/research/README.md:579` and `_lym/landing/summary.md:47-63`

**Issue:**
The round-2 arbiter ruling on F9 keeps the after figures from 9c7c8085e.
It asks the study outcome, its index entry and the change description's measured section to say which tree those figures came from.
They must also say that later commits changed what the tests run, so fabriccli's fall on the tree that lands is somewhat below 321.
None of the three does this at HEAD 07b825d21.

The study and the index entry give "a tier2 fall from 5,041 git processes to 4,720" and "a fall from 9,345 to 9,300" with no tree named.
They read as the change's result.
Their clause "which no run measured" covers the dobby readings test only, not the restored `remove` run.

`_lym/landing/summary.md:48` says "The before run was on the base `f23830443` and the after run on this change's final tree", and the reflog disproves it.
The reflog puts 9c7c8085e at 17:25:36 and 4efe57576 at 17:48:09, and the summary gives the after run as measured at 17:27:20.
The fabriccli census file the summary's second table cites, `.scratch/census-fabriccli-final.jsonl`, was written at 17:28:22, also on 9c7c8085e.
Line 59 still calls it "one census of the final tree".
4efe57576 restores the `remove` call in `TestCommand_HubMutationScenario`'s push-and-unwire step.
The base ran that call and 9c7c8085e dropped it.
On the tree that lands, fabriccli's after count is therefore above 4,720 and its fall below 321, by an amount no run measured.
Line 58, "Its measured fall of 321 passes that half", states the 9c7c8085e fall as the change's own.

The rest of the diff was read for correctness, and no new defect was found.
The remove scenario's shared copy for the settling and owed-landing steps keeps the order the scenario needs.
Each `FABRIC_SKIP_PUSH` subtest copies the template after the earlier subtest's `t.Setenv` has been restored.
The push-and-unwire step's copied hub shadows the scenario's hub only inside that step.

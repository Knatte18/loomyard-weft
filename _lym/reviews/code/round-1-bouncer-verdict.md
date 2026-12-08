---
verdict: CONTINUE
rationale: "Round 1 carries one BLOCKING finding (F1) and a gating design finding at MEDIUM (F3); no finding was relabelled, and the one focus departure (TestArea not run) is ratified."
---

F1 says the restored `TestArea` asserts a denial that the shipped ruleset does not make.
F3 says the grant list file is missing from the inputs a write grant must not reach.
Either one alone keeps the loop open.

Focus departure: ratified.
The reviewer did not run `TestArea` because the test reaches the user session bus, which that session must not reach.
F1 therefore rests on source reading and on the rights `TestRuleset` pins, and the other kernel-only expectations remain unverified by a run.

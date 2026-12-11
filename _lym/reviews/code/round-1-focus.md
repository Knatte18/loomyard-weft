---
round: 1
focus:
  - "Write paths against the record's 'a task write': enumerate every board write that can file a task, make an entry a task or change a task's body (UpsertTasksBatch, MergeTasks and any other verb or non-CLI caller beside UpsertTaskReporting and PromoteTo), and settle for each whether the steps warning reaches the one who wrote the body."
  - "internal/boardengine/siblings.go and board.go trigger conditions: settle which transitions leave a task newly exposed to a refused step (recipe changed away from hardener, a done task reopened, a promote that changes nothing, a promote that sets a recipe) and whether each warns as the doc comments say."
  - "internal/boardengine/outsidesteps.go patterns against the three steps the record names: try plausible task wordings of each step (including the trial's own board entry and phrasings in docs/research/typescript-hub-trial.md) and ordinary bodies of this repository's tasks that mention hubs, config, tasks or runs, and settle which are missed and which warn wrongly."
  - "The refusal claims: check against the actual session guards that cloning a hub, writing hub-wide config, creating tasks on another hub and starting runs on another hub are each refused to a run's session, that the hardener exemption holds for all of them, and that 'the operator or the hub orch' is who may take each."
  - "Wording agreement: compare the help text in internal/boardcli/cli.go, the '# Steps outside a run' section in doc.go, the doc comments, the warning string and the two docs/research files with what the code does, including the repository's comment and prose conventions; check whether any other reference or stencil describing board upsert or promote output needs the new warning."
  - "internal/boardengine/outsidesteps_test.go and the CLI layer: settle whether the joined record and steps warnings of the 'warning' envelope key are covered and read well together, and whether each test case checks what its name says at the cost it adds."
---

Seed focus for round 1, drawn from the decision record's Goal section and the two commits under review.
The record's other sections are empty and the run has no plan, so the Goal's quoted decision is the answer key.

---
round: 1
focus:
  - "internal/dobbyengine/piecer.go, the nudge verb's command against creel's post verb: do --wait-reply and --timeout exist with this syntax (including the 5m0s form), can a piecer session use them with an <agent> addressee in another worktree, does a reply or a timeout come back in the verb's output as the wording says, and what happens on a refused or undeliverable post?"
  - "The waiting piecer: can anything cut the wait short or misread it while the piecer blocks, such as shuttle or watchdog idle and stall detection, the piecer's own time limit, a reply routed or delivered by hook elsewhere, or several nudges in one run that together outlast beam.piecer_timeout_min?"
  - "Wait length against the foreground-timeout engine block: for every engine a piecer can launch on and every value beam.piecer_timeout_min accepts (including very small and very large), does the tool timeout the stencil names exceed the wait, and does the block render for each engine?"
  - "contracts/stencils/beam/beam-template-piecer.md: how does the text read when the settlement table withholds the nudge verb (the unconditional 'Run `nudge`' line, the creel log fallback), and does it keep the earlier rules on reading the journal and on nudging again after the dobby's nudge?"
  - "ReadForEngine in PiecerPrompt: do other readers, validators or tests of the piecer stencil (hub-local stencil overrides included) stay consistent with an engine block in it?"
  - "Docs and description: do other documents or config comments describing the piecer's nudge or beam.piecer_timeout_min need the change, and do the claims in _lym/landing/summary.md, its Merge danger door and blast radius included, hold against the diff?"
---

The answer key leaves two ways open, and the diff takes the second: a bounded wait in the piecer's nudge verb.

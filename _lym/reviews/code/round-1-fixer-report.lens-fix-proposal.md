```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposed changes (F1, F2) that the fixer carried out.

**1. MEDIUM: the broker test's `Loosened-Check:` trailer in 08769adaa has no measured cause**
- **Changed text:** `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker — the tented call window, 45 s to 120 s — shared with the two tests above; this test's caller keeps the 5 s cap, so the wider window costs it time only when a call never ends`
- **Problem:** F2's proposal allowed a second trailer that only states the caller keeps the 5 s cap. Carried out that way, it repeats F2's own premise ("gives no measured or derived cause") for this test.
  - "shared with the two tests above; …" says why the widening is harmless, not why it was needed.
  - "the two tests above" means nothing once a reader takes that trailer's cause on its own, as drift does (`drift-template-judge.md:69`: "copy the cause into `cause`").
- **Rule:** `loom-fragment-loosened-check.md:14` says "The cause is a measurement", and `loom-rubric-code-review.md:96` makes a widening without a measured cause a finding.
- **Way to close it:** pushed history is not rewritten, so a later commit would add a trailer for this test. Its cause should stand alone: `brokerCallWindow` is one constant, and the git-shim and merge tests' calls can wait two 30 s answers, past 45 s, after a brokered commit passed 5 s under load.

**2. LOW: two trailers in 08769adaa overstate what was measured**
- **Changed text:** "30 s is the cap a stage and commit with a 201 ms brokered median needed after passing 5 s under a loaded run", and "30 s is the cap a merge step's join needed after passing 5 s under a loaded run".
- **Problem:** the runs show only that 5 s was passed. Nothing in the review or the earlier commit shows that 30 s was needed; it is a chosen value.

**Checked and holding**
- **F1:** the word "default" is right, since the shipped `keep_warm_cap_roles` is `{}` (`template.yaml:9`), and the tests override only `darn` and `webster`.
- **F2's derivation:** commit hooks run in the shim (`internal/gitshim/run.go:303`), so a hook's stage and the commit are separate broker answers. A gated call's start and join are also capped separately.
- **F2's "only when a call fails":** the fixer's "only when a call never ends" is the more accurate wording.

**Tool calls**
- One `grep` of `internal/gitshim/run.go` and claudeengine's `template.yaml`: my context lacked where the commit hooks run and the shipped `keep_warm_cap_roles` value.

I created no throwaway repositories.

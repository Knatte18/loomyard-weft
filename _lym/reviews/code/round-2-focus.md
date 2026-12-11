---
round: 2
focus:
  - "Does every recipe's build row run the format step before the rows after it, even when the code review approves at once? Check in particular the arras Weave row, which ends at Webster's own verify gate (websterengine.NewVerifyGate, internal/websterengine/runlevel.go), and the sampler Sampler-Session row, which has no gate (contracts/recipes/sampler-recipe.yaml). Does a format commit made after Webster's run trip any of Webster's fix-commit checks?"
  - "In internal/sourceformat/step.go Step.Run, does every path that returns after Format has rewritten files (a headTree error, a StageAndCommit error, or committed=false with files rewritten) leave the working tree as the step found it, so the clean-tree check of the verify gate it wraps (internal/loomshed/verifygate.go) never fails the arrival on the formatter's own edits?"
  - "When the format step skips or fails a language, does that note reach the row's output (through internal/loomcli/fmtverb.go formatStepOf, shedrecipe.Env.FormatStep and loomshed.WithFormatStep), not only lym's log, and without ever turning the gate's result into a failure?"
  - "Does the go-format kind in internal/sourceformat/format.go Format leave alone a Go file whose path has a testdata element, as the deleted internal/testkit/gofmt_test.go exempted such files, and does a TestFormat row cover that case?"
---

Each entry names a site where a gating finding was open in round 1. A round-2 reviewer should settle each question from the diff as it now stands.

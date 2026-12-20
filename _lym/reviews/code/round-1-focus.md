---
round: 1
focus:
  - "internal/hardencli/cli_integration_test.go: set every check of the deleted TestSandboxNew_DeploysInsideTenter and the old TestSandboxVerbs against the folded flow. Is each rule still kept, on each branch (non-Linux, Linux with tenting n/a, Linux with a kernel that enforces), with assertions that can still fail for the reason they name?"
  - "TestSandboxVerbs now turns shuttle.tenting on and sets a stub tenter on PATH for the whole flow on Linux, and no longer calls t.Parallel. Does any later step (builds, reuse, list, clear, refusals) now run under conditions that change what it checks, and do the refusing step and the first `new` leave the state the later deploy-count assertions assume?"
  - "The refusal steps now share one worktree that moves from no seed to a darn seed to an existing sandbox root. Does each step still test its own condition, with no state carried over from an earlier step or from the hardener worktree?"
  - "The comments added or rewritten in the test file, and the testmain_test.go package comment: do they follow the repository's comment conventions and match what the code does?"
  - "The record's Measure section asks for processes, git calls and top-level tests before and after, and Scope asks to say so if the fold sheds little. Do the commit message and any change description state these, and does the commit message describe the diff accurately?"
---

Seed for round 1. There is no plan, so the decision record is the only answer key. The diff is one commit touching one test file.

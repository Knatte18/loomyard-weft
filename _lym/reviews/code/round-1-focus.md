---
round: 1
focus:
  - "Root cause (commit febba343b message, internal/tenting/missinglayer.go, docs/research): does the evidence show that a lym binary replaced during tenter's start is what refused the observed commit on `sbone`, given the times in the decision record's Goal and the later start that passed? Trace the namespaces probe's self-mount in the code and check that each statement about the cause is supported."
  - "Fix placement: should the probe that mounts its own binary by name be fixed where it runs, or is starting tenter again in the caller the right fix? Settle whether a replaced binary can still produce a missing-layer refusal (another layer probe, repeated installs, a start path without the retry)."
  - "Scope of the retry: list every site that starts tenter (check starts, the gitexec Runner, one-off host git verbs, forwarded writes, launch and revival) and settle which pass through StartThroughReplacement, and whether each start error holds tenter's stderr so MissingLayer can match it."
  - "StartThroughReplacement's detection (internal/tenting/missinglayer.go): does the stat-before and stat-after comparison of `program` hold for the paths callers pass, including a long-lived process whose own binary was already replaced, a wrapper that is not tenter, and a zero Confinement? Is a refused start in the Runner left with nothing to undo (spool, process, pipes) before it is started again?"
  - "Refusal routing: HostGitStartRefusal against the other users of HostGitRefusal and tenting.ErrRefused. Does the new error still match the sentinels callers test with errors.Is, do all paths that can meet a missing layer under an approved policy get the new text, and is the repair it advises (run `lym tenter approve`, answer no) what that command actually does?"
  - "Tests: does the new subtest in internal/fabricengine/broadhostgit_linux_test.go exercise the Runner and verb paths the brokered commit takes, or only OpenHostGit and CheckHostGit? Would it fail without the retry, and does it restore the shared tenter binary on a failing path?"
  - "Repository rules: the new import from internal/gitexec to internal/tenting (or its existing form), and whether docs/overview.md, pattern/PATTERN-tent-git-writes.md, package comments and the research record's outcome agree with what the code does."
---

Seed focus for round 1, drawn from the decision record's Goal and the committed diff. No round has been judged yet.

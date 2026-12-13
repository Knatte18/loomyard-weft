---
round: 1
focus:
  - "internal/burlerengine/shellwords.go, shellVariables.apply: can the audit hold a value the shell would not have at the point of a git invocation, so that a write outside every fork-created repository is not counted? Settle it by method over every way a shell sets, changes or unsets a variable (compound or array assignment, builtins that take a name as an operand, parameter expansions that assign, eval or source), not only the forms the tests name."
  - "internal/burlerengine/shellwords.go with cluster.go runsMutatingGit: segments are split at ;, &, |, and newlines alike. Does an assignment that the shell skips or confines (after && or ||, in a pipeline, in the background, in a subshell, group, function body, loop or conditional) still take effect in the audit?"
  - "internal/burlerengine/shellwords.go, expand: compare the expanded text with what the shell passes to the command (quoted, escaped and braced forms, empty values, unquoted values that split or glob, tilde, command substitution), and check every consumer of the expanded words, including the command name, cd, push destinations, remote and config operands, not only git -C."
  - "internal/burlerengine/cluster.go describeGitDirectory and forkViolation, with doc.go and the changed test expectations: does the error name the directory and the reason truthfully in every branch, including after expansion changed what the message prints, and in the push way-forward text?"
  - "contracts/stencils/burler/burler-cluster-fan.md and burler-fix-self-check.md, with doc.go: does the rule told to a fork match what the audit does, in both directions, and do the two stencils agree?"
  - "Answer key scope: check the two commands quoted in the decision record against the new tests and the code, including the parts the record elides, to settle whether the reported failures are resolved."
  - "The move of the word-splitting and path functions from cluster.go to shellwords.go: is anything beyond the stated behaviour change altered, and is the commit message accurate about the move and the file-length ratchet?"
---

Seed pass. The diff widens what the fork audit accepts, so the first round should weigh the risk of an
uncounted outside write as well as whether the reported false rejections are gone.

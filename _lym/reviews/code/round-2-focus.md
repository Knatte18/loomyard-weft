---
round: 2
focus:
  - "internal/burlerengine/shellwords.go, splitShellSegments and shellVariables.apply: does every NAME=value the audit honours take effect in the shell for the later git command? Check assignments after && or ||, in a pipeline, in the background, in a subshell (also glued as (d=x;), inside $(...), and in loop, if, case or function bodies. Also check that the reported commands in TestFirstMutatingGitCommandScopesToForkRepositories (internal/burlerengine/cluster_test.go) still pass."
  - "internal/burlerengine/shellwords.go, shellVariables.expand: does the audit resolve the same directory the shell would for a quoted and for an unquoted expansion, when the known value holds whitespace or glob characters such as d='/tmp/r/x -C /srv/target'?"
  - "internal/burlerengine/cluster.go, forkRepositories (rootOf, record, leadsInto, sourceLeadsIn): can a path that still holds an unexpanded $ match a created repository, for example git -C $d/$e with $e unknown, or a repository recorded under a literal $x that the shell later changes? Are the doc claims in cluster.go and internal/burlerengine/doc.go about unresolvable variables true of the code?"
  - "internal/burlerengine/shellwords.go, the forget step of shellVariables.apply: which ways of changing a variable leave the audit holding its old value? Consider +=, array element assignment, printf -v with the name attached, eval strings with several assignments, and source or dot."
  - "contracts/stencils/burler/burler-fix-self-check.md, contracts/stencils/burler/burler-cluster-fan.md, internal/burlerengine/doc.go and the mutatingGitCommands doc in internal/burlerengine/cluster.go: do they state the variable rule the code applies, including when a later word forgets a variable, so a fork that follows the prompt is not counted?"
  - "internal/burlerengine/cluster.go, describeGitDirectory: is the path and reason in the error right for an anchored path that climbs above its ~ or $ anchor, and for a single-quoted '$d'?"
---

The entries follow the areas where the audit's model of a shell variable may differ from the shell's.

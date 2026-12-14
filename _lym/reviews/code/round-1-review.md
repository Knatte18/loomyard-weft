---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/cluster.go#pushMutates
    summary: A push under --git-dir or --work-tree, and every push after a git remote change under either option, is counted under a push rule whose error names neither the option nor git -C, and rulePushToRemoteOutside then states a false reason; the decision record asks the audit's error to name git -C, and the diff reaches only the ruleOutsideCreated path.
    fix: "In internal/burlerengine/cluster.go add two rule constants beside the others, rulePushUnderRepositoryOption = \"a push under --git-dir or --work-tree, which the audit never places; a fork reaches a repository it created only through git -C <dir>\" and rulePushAfterRepositoryOptionRemoteChange = \"a push after a git remote change under --git-dir or --work-tree, which the audit never places; a fork reaches a repository it created only through git -C <dir>\". In pushMutates, after the pushRedirect check and before the --repo loop, return from, rulePushUnderRepositoryOption when invocation.repositoryApart. In recordRemote, inside the !invocation.dirKnown branch, call repos.redirectPushes(rulePushAfterRepositoryOptionRemoteChange) when invocation.repositoryApart and keep rulePushAfterUnknownRemoteChange otherwise. Update the matching sentences of the mutatingGitCommands doc comment and of internal/burlerengine/doc.go (the push paragraph ending 'Nor does a push after a git remote change in a directory the audit cannot resolve.'). Add two rows to TestAuditClusterRound in internal/burlerengine/cluster_test.go, in the style of the row the diff added: 'git init /tmp/r; git init /tmp/s; git -C /tmp/r remote add o /tmp/s; git --git-dir=/tmp/r/.git push o main', and 'git init /tmp/r; git init /tmp/s; git --git-dir=/tmp/r/.git remote add o /tmp/s; git -C /tmp/r push o main', each with errSubstr holding the new rule text including 'git -C <dir>'. Unverified: the wantWayForward of each row, which follows violationWayForward from targetUntouched and pushFrom (pushFrom is \"\" for the first row, /tmp/r for the second); read it off violationWayForward when writing the rows."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: contracts/stencils/burler/burler-fix-self-check.md:70
    summary: "The reason given for counting both options covers --git-dir alone only: under --work-tree alone git finds the repository from the directory it runs in, which may be the target, and no reason is stated for that case; the same partial reason sits in burler-cluster-fan.md, the mutatingGitCommands doc comment and doc.go, where doc.go's 'so the audit never places such a call' is offered for both options."
    fix: "Extend the reason in all four places to cover both options, as in: 'since under --git-dir alone git takes the directory it runs in as the working tree, and under --work-tree alone it finds the repository from that directory'. Sites: contracts/stencils/burler/burler-fix-self-check.md line 70, the matching clause of the boilerplate in contracts/stencils/burler/burler-cluster-fan.md line 22, internal/burlerengine/cluster.go line 166 in the mutatingGitCommands doc comment, and internal/burlerengine/doc.go line 293. Keep the two stencils word for word alike."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/cluster.go#describeGitDirectory
    summary: For an invocation after a bare cd or cd - that also carries --git-dir or --work-tree, the repositoryApart case wins and the error names only the option; its git -C advice omits that a relative git -C after the bare cd still counts, so a fork following it is halted again.
    fix: "In describeGitDirectory, carry whether the starting directory was lost by a bare cd separately from repositoryApart (runsMutatingGit already knows dirKnown before parseGitInvocation; pass it into gitInvocation as a field such as startUnknown, set from the dirKnown argument of parseGitInvocation), and when both hold return the repositoryApart wording followed by ', after a bare cd or cd -, from which only a git -C path starting at / or ~ passes'. Add one row to TestAuditClusterRound for 'cd; git --git-dir=x commit -m x' asserting that text. Unverified: that isAnchoredShellPath accepts exactly / and ~ anchors; read it in internal/burlerengine/shellwords.go before wording the text."
---

### [MEDIUM] Push rules under --git-dir or --work-tree never name git -C

**Location:** `internal/burlerengine/cluster.go:359` (`pushMutates`), `internal/burlerengine/cluster.go:446` (`recordRemote`)

**Issue:** `parseGitInvocation` clears `dirKnown` for either option, so `rootOf` gives no root and `pushMutates` keys the remotes by `""`.
`git init /tmp/r; git init /tmp/s; git -C /tmp/r remote add o /tmp/s; git --git-dir=/tmp/r/.git push o main` is counted as `rulePushToRemoteOutside`, "a push to a remote the fork did not point into a repository it created", which is false.
`runsMutatingGit` fills `directory` only for `ruleOutsideCreated` (`cluster.go:255`), so this error carries neither the option nor `git -C`.
A `git remote` change under either option sets `rulePushAfterUnknownRemoteChange`, worded "in a directory the audit cannot resolve", the very phrase the diff narrowed to a bare cd in `describeGitDirectory`.
The record's goal asks for the allowed form "in the audit's error", with no limit to one rule, and the stencils' push clause names a `git remote` change under these options as a cause, so forks are told one thing and the audit's push errors another.
All three lenses raised this; filed once as one method gap across the push paths.

### [LOW] The stated reason covers --git-dir alone, not --work-tree

**Location:** `contracts/stencils/burler/burler-fix-self-check.md:70`

**Issue:** Both stencils say a write under `--git-dir` or `--work-tree` breaks the rule "since under `--git-dir` alone git takes the directory it runs in as the working tree".
That holds for `--git-dir` alone, per git's documented default when no work tree is set.
For `--work-tree` alone git discovers the repository from the directory it runs in, so the write may land in the target's repository; the sentence gives no reason for that case.
`doc.go:293` draws "so the audit never places such a call" from the `--git-dir` reason alone, and `cluster.go:166` does the same.
The commit message makes the same claim; a commit message is not fixable here and is not part of this finding.

### [LOW] Bare cd plus a repository option gives incomplete advice

**Location:** `internal/burlerengine/cluster.go:273`

**Issue:** `cd; git --git-dir=x commit` reaches the `repositoryApart` case, which tells the fork to use `git -C <dir>`.
After the bare `cd`, a relative `git -C` still leaves the directory unknown (`cluster.go:240`), so the next attempt halts again, this time with the bare-cd wording.
The fork learns the second reason only from a second halt.

## Rejected

- Affected-set finding 1 (MEDIUM consistency, `rulePushAfterUnknownRemoteChange` wording): the same defect as F1's remote-change half; merged into F1.
- Scope finding F1 (MEDIUM scope): the same defect as F1; merged, kept as `design` since it is one method gap across the push rules.

## Focus checks

- Every way an invocation reaches the new wording was walked: `-C` before or after either option sets `repositoryApart` and keeps `dirKnown` false; a bare cd or cd - alone gets the narrowed wording, which is now accurate; `--work-tree` alone and an unresolvable value reach the new wording; pushes and remote changes do not (F1); bare cd plus an option is F3.
- The two stencils carry the same sentence and agree with each other and with the code, which counts every mutating subcommand under either option; no stencil rule was dropped or weakened.
- The stated reason: F2.
- The new test row exercises the `ruleOutsideCreated` path in the `=` form; existing rows at `cluster_test.go:523-525` and `633-634` cover the counting of both options. The push paths are uncovered, and F1's fix adds the rows. The `Root-Cause:` trailer names the wording and prompt gap the diff removes, which matches the halt the record describes under the option the diff takes.

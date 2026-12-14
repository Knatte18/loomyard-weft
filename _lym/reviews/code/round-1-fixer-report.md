---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed text, that only a git -C path starting at / or ~ passes after a bare cd, is false: parseGitInvocation never restores dirKnown on -C, so every git -C after a bare cd counts, and only a cd to an anchored path in runsMutatingGit restores it. The error says so instead. The unverified fact was read: isAnchoredShellPath accepts /, ~ and $, and a path still holding a $ matches no created repository."
---

## Changes

Commits `938f0dc89` and `4c2dad956`.
The findings share `internal/burlerengine/cluster.go`, so they were fixed as one group.

- **F1:** `pushMutates` returns `rulePushUnderRepositoryOption` under `--git-dir` or `--work-tree`,
  and `recordRemote` sets `rulePushAfterRepositoryOptionRemoteChange` for a remote change under either.
  Both name `git -C`.
  The doc comment of `mutatingGitCommands` and `doc.go` say so.
- **F1 behaviour change:** a push under either option now counts even when its destination is a path inside a created
  repository, which passed before.
  This matches both fork prompts and the existing sentence that any invocation with either option counts.
- **F2:** the reason covers `--work-tree` alone in both stencils, the `mutatingGitCommands` doc comment and `doc.go`.
- **F3:** `gitInvocation.startUnknown` records a bare `cd` apart from the repository options,
  and the error then adds that `git -C` passes only once a `cd` to a path starting at `/` or `~` precedes it.
- **Tests:** three rows added to `TestAuditClusterRound` and two to `TestMutatingGitCommandsNameTheBrokenRule`.
  The existing row "push after a remote change in an unknown directory" now reaches that rule through a bare `cd`,
  since its old `--git-dir` command names the new rule, which has its own row.

Red-checks, each run with the covered code broken and then restored to an empty `git diff`:

- "a commit under --git-dir after a bare cd also names the cd that git -C needs": failed without the suffix.
- "a push under --git-dir names git -C as the form that passes": failed without the `pushMutates` check,
  and again without `afterBareCdAdvice` in the rule.
- "a push after a remote change under --git-dir names git -C as the form that passes": failed with the old rule choice,
  and again without `afterBareCdAdvice` in the rule.
- "push after a remote change under --git-dir": failed with the old rule choice.
- "push under --git-dir to a path inside a created repository": failed without the `pushMutates` check.
- "push after a remote change in an unknown directory": failed when `recordRemote` always chose the option rule.

## Self-check

- fix-code-correctness, LOW, the push errors omit the bare `cd` condition on `git -C`: fixed, both push rules end with it.
- fix-proposal, LOW, the same omission: merged with the above, fixed.
- fix-code-consistency, LOW, the same omission: merged with the above, fixed.
- fix-proposal, LOW, the `--work-tree` reason does not support its conclusion: fixed, the reason adds that git works
  on the files of the named tree.
- fix-code-consistency, LOW, the same gap in the reason: merged with the above, fixed.
- fix-code-consistency, LOW, the doc comment of `TestFirstMutatingGitCommandScopesToForkRepositories` omits that a push
  under either option never passes: fixed.

## Disputed

## Deferred

## Rulings

# Judge review forks by what changed in the target

A review round was thrown away, and its run halted, whenever the audit of a fork's git commands could not place one of them.
A commit in a throwaway repository named through a loop variable was enough, and so was a push between two throwaway repositories after an `ln`.
Neither touched the reviewed repository.

The audit now compares the repository's git state from before the forks started with its state once they finished.
It covers HEAD, the index, the working tree, local branches, tags, the stash and the branch's head on origin.
A difference fails the round, and the error names what changed.
With no difference the round stands, however the commands are written.
A fork that called a write tool, spawned a subagent or was given a name still fails the round.

## How the state is recorded

- `internal/gitmark` takes a mark of a worktree and names the differences between two marks.
- A `PreToolUse` hook on the Claude engine runs the hidden `lym shuttle hook-fork-target` before each fork starts.
  `lym shuttle await-forks` takes the second mark when the last fork has finished.
- If a session never makes that wait, a review is compared with the end of its run, since the reviewer changes nothing either.
  A fixer commits after its forks, so there the round gets a warning that the target was not compared.
- `.scratch` and the round's own output files are left out.

## Changes made by others

- A branch checked out in another worktree is not compared.
- A push of the branch's own commits does not count as a change on origin.
- Every worktree shares the other branches, the tags and the stash.
  A change to one of those fails the round only when a fork's command writes it by name, and is a warning otherwise.
  A fork that writes such a ref through a variable is therefore only warned about.

## Pushes

The comparison cannot see a push to a remote, so that is all the audit still reads commands for.
A push from a repository that is not a throwaway one fails the round.
A push the audit cannot place, or one from a throwaway repository to a network address, is a warning.
A push from a throwaway repository to a local path now passes; before, the audit had to know the destination.

The fork instructions drop their rules on variables, segments and `--git-dir`.
Warnings are kept in the round's usage record as `review_warnings` and `fix_warnings`.

## Tests

New top-level tests:

- `TestCompareNamesWhatChangedInTheWorktree`: the differences between two marks of a real worktree, in a new package.
- `TestForkAuditNamesOnlyWhatChangedWhileTheForksRan`: several waves of forks in one run, which no test reached.
- `TestHookForkTargetVerbMarksTheTargetOnlyForAFork`: the new hidden verb.
- `TestReadForkCommandsNotesEachPushThatMayLeaveTheThrowawayRepositories`: how a push is read.
  It replaces `TestFirstMutatingGitCommand`, `TestFirstMutatingGitCommandScopesToForkRepositories` and `TestMutatingGitCommandsNameTheBrokenRule`, whose rules are gone.

The two halts that prompted this are rows of `TestAuditClusterRound`.

To check by hand, and not run: a fanned review with a live Claude session, to see `fork-target.json` appear in the run directory before the first fork starts and gain its second mark after the wait.

## Merge danger

**Door:** two-way
**Blast radius:** burler

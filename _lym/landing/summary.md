# Judge a review fork by what changed in the target, not by its commands

The fork audit failed a review round, or a fixer's self-check, when it could not place a fork's git command from its shell text.
Harmless experiments in a throwaway repository under `.scratch` halted runs that way:
a commit in a repository named through a variable, and a push between two throwaway repositories after an `ln`.
The audit now compares the target's git state before and after the forks,
and reads the commands only for pushes and for the shared refs they write.

## What changes

- The new `internal/gitmark` package records HEAD, index, working tree, local branches, tags, stash
  and the branch's head on origin, and names what differs between two such marks.
- A spec that names a `ForkTargetDir` gets that worktree marked before its forks start,
  by a `PreToolUse` hook on the Claude engine (the hidden `shuttle hook-fork-target`),
  and again when `shuttle await-forks` sees them finished.
- A changed target fails the round, and the error names what changed.
  An unchanged target passes, however the commands are written.
- A `git push` from a repository that is no throwaway one still fails the round, even when it was refused.
  A push the audit cannot place, or cannot tell how the command runs, is a warning.
- Audit warnings reach the round's usage record as `review_warnings` and `fix_warnings`, on failed rounds too.
- The fork instructions drop the rules on how a git command must be written, and say the target is compared.

## Design decisions

- Worktrees share branches, tags and the stash, so a change of one counts only when a fork's command writes that ref.
  Otherwise another session may own the change: it warns, or says nothing for a branch a worktree has checked out.
- Origin taking in the branch's own commits does not count.
  Any other change of HEAD, index, working tree or the branch on origin fails the round, whoever made it.
- A target, or a point of it, that could not be compared is a warning, never a halt.
- A review compares up to the end of its run when the end of the forks was not marked,
  since the reviewer changes nothing either.
  A fixer commits after its forks, so there the audit only warns.
- `.scratch`, the round's output files and the lens reports beside them are not part of the target.
- Only the session's own fork spawns mark the target; a fork spawned by a subagent does not.

The full rules are in the fork-discipline section of `internal/burlerengine/doc.go`.

## Known limits

- A push with an option such as `--mirror` is not charged with a ref change when it reaches the target
  through a remote that the fork added to a repository it made with `git init`.
- A fork command whose directory the audit cannot place, such as `git checkout -b`,
  still counts for a branch it names when no worktree holds that branch.

## To check by hand

The first six are behaviours the code is meant to handle and are worth confirming there:

- A push from a `.scratch` directory where the fork made no repository warns instead of passing as throwaway
  (`internal/burlerengine/forkcommands.go`).
- A violation's error still names an outside push and the changes no fork command accounts for
  (`internal/burlerengine/cluster.go`).
- A push line in a here-document that may be only text warns instead of halting the round
  (`internal/burlerengine/forkcommands.go`).
- An unreadable index or working tree leaves the other points of the target compared
  (`internal/gitmark/gitmark.go`).
- A push behind a wrapper, `bash -c` or a substitution warns instead of passing in silence
  (`internal/burlerengine/forkcommands.go`).
- A shared ref of the target written through a variable or `--mirror` fails the round, not only warns;
  the exception is under `## Known limits` (`internal/burlerengine/forkcommands.go`).
- No test covers the fork target on probed and resumed tables (`internal/burlerengine`),
  or the review producer recording warnings on a failed round (`internal/shedadapters/burlerreview.go`).

## Merge danger

**Door:** two-way
**Blast radius:** burler

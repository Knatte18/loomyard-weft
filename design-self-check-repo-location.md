# Self-check fork's throwaway repository: location is ambiguous and the fork cannot remove it

`self-check-repo-location` · Note · bug, burler, stencil

Imported from [issue #352](https://github.com/Knatte18/loomyard/issues/352).

**What happened.**
A self-check fork of a code-review fixer made a throwaway repository under `.scratch`.
It was then denied removing it, and the directory `.scratch/follow.<suffix>`, holding a `.git`, was left behind.

The fork boilerplate (`contracts/stencils/burler/burler-fix-self-check.md`) says:

> never write, edit or delete a file outside a throwaway repository you created as below
>
> you may change state only in a throwaway repository you create outside the target

**Why it is abnormal.**
- "Outside the target" names no location. `.scratch` lies inside the worktree by path, so a fork can take it as an allowed place or a forbidden one.
- The engine edit directive tells agents to put scratch files under `.scratch/`, and also says never to create a git worktree, clone or checkout there. It does not mention `git init`.
- The fork could create the repository but not remove it, so it leaves litter.

**What to do.**
Name the directory where a fork may create a throwaway repository, consistently with the edit directive.
Let the fork, or the fixer after it, remove what the fork created there.

Provenance: task `record-history-check-cpu`, note `burler-code-r1.md`.

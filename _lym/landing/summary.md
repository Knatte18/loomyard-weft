# Warn when a task body asks a run for a worktree on another hub

A run's session is refused `lym fabric add` and `lym fabric remove` on another hub, a sandbox hub included.
The writer of a task learned of that limit nowhere,
so a task could ask its run for a throwaway worktree that the run then could not make.

A write that files such a task or edits its body now reports the steps warning for
"adding or removing a worktree on another hub (a sandbox hub included)".
As for the other steps, a retitle or relabel stays silent,
so an open task that already names the step gets no warning from it.
The warning refuses no write, and what a session may do is unchanged.
The package docs in `internal/boardengine` state the limit too.

Closes #563

The step is found when one paragraph of the body names another hub and either

- the word "worktree" together with a verb or phrase such as "make", "remove", "spin up" or "throwaway worktree", or
- the `lym fabric add` or `lym fabric remove` command.

To check by hand:

- The worktree wording match in `internal/boardengine/outsidesteps.go` is a fixed list and can miss a request.
  "Start a worktree in the sandbox hub" gives no warning, since a bare "start", "run" or "use" would match ordinary prose.

## Merge danger

**Door:** two-way
**Blast radius:** board

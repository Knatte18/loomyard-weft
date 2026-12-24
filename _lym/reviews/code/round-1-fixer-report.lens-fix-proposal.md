```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed, or with small changes. I found two problems by reading the code in context; I ran nothing.

**1. BLOCKING: F2's proposal can now halt a round on another worktree's commit (`forkcommands.go` `refWrite.writes`, `cluster.go` `judgeTarget`)**

Summary: a fork command that only mentions a checked-out branch, such as `main`, now counts as writing it.

- Before the fix, `refChanges` dropped held branches, so another session moving `main` could never be held against a fork.
- Now `CheckedOut` changes count whenever `writesRef` is true. The literal-name match is not gated on `outside`.
- Throwaway-repository case: `git -C $d push origin main`, `git -C "$d" checkout main` or `git -C $d branch probe main`. The placement is unknown, so it is not `placedInThrowaway` and is recorded with the word `main`. The orch or another worktree merges into `main` during the round, and the result is "fork(s) changed the target".
- F13 makes this wider. After any `$(...)` or `(` in a command, `cd .scratch/r &amp;&amp; git checkout main` also has an unknown directory, so it is recorded the same way.
- Target case: `git checkout main -- file.go`, or `git tag x main`, reads `main` and does not write it, but is charged for its movement.
- The fixer narrowed only `fetch`, `pull` and `worktree` to the words they write. The goal says another session's change never halts a round.
- Possible direction: for a `CheckedOut` change, count only calls that can move a branch checked out elsewhere (`update-ref`, `branch -f/-D/-M`, push or fetch destination), and only when placed outside.

**2. MEDIUM: F7 still misses a quoted substitution that opens the word (`forkcommands.go` `commandWords` and `hidesPush`)**

Summary: `out="$(git push origin main 2&gt;&amp;1)"` and `"$(git push)"` give neither a violation nor a warning.

- The quoted run is one word. `commandWords` cuts it at `(`, leaving the single word `git push origin main 2&gt;&amp;1)`, then trims the `)`.
- `isGitExecutable` is false for that word.
- `hidesPush` then finds no `(` or backquote left in it, and it is no wrapper or shell.
- `echo "$(git push)"` and the unquoted `out=$(git push …)` are caught, so only this form passes silently.
- The new doc sentence in `internal/burlerengine/doc.go` says a push "in a substitution" is a warning.

I found no concrete breakage in the proposals for F1, F3, F4, F6, F10, F11, F12, F14, F15 or F17. F8's proposal does turn a real push after a here-document holding a backquote from an error into a warning; the review accepted that trade, so I do not count it.

Tool calls: none. Throwaway repositories: none created.

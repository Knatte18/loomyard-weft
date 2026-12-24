```yaml
lens: fix-code-correctness
outcome: reported
```

Task: a correctness check of the code the fix changed. I traced it by hand from context and ran nothing.

**1. MEDIUM: F2 now lets a push or an unplaced call from a throwaway repository blame the fork for another worktree's commit** (`cluster.go` `judgeTarget` with `forkcommands.go` `writes`)
- A fork runs `git init .scratch/r &amp;&amp; git -C .scratch/r push ../o.git main` to test git behaviour. `mayWriteTargetRefs` keeps every push, so the refWrite words are `["../o.git","main"]`.
- Another session commits on `main`, which is checked out in the prime worktree. The change has `Ref: refs/heads/main` and `CheckedOut: true`.
- `writesRef` matches the literal name, so the round halts with "fork(s) changed the target". Before the fix, `refChanges` dropped held branches.
- `git -C $d branch -f main` in a throwaway repository does the same.

**2. MEDIUM: `--all`, `--tags` and `--mirror` pushes between throwaway repositories charge unrelated refs** (`pushedPrefixes` and `writes`)
- `prefixes` applies whatever the placement. A push from the target is already a hard error, so in practice the prefixes only decide throwaway and unplaced pushes.
- `git -C .scratch/r remote add origin ../o.git; git -C .scratch/r push --mirror origin`: `origin` has no `/`, so the prefix is `refs/`. Any branch, tag or stash another session changes during the round, checked out or not, then halts it. `push --all .` does the same for branches.
- `git -C $d push --mirror x` is charged too.
- The new `doc.go` text says "Run in the target, it may also write it through a variable or an option such as --mirror". The code applies the option from anywhere.
- A clone of the target that pushes `--mirror origin` does need charging, so a fix has to tell that case apart. One way is to check whether the pushing repository was cloned from a path outside the throwaway repositories.

**3. MEDIUM: a `fetch` with an unknown word blames the fork for every shared ref** (`fetchedRefWords` and `writes`)
- `git fetch origin "$b"`, or `git fetch origin $(git branch --show-current)`, run in the target, keeps the `$` word. `outside` plus an unexpanded word makes `writes` true for every ref.
- Any other worktree's commit during the round then halts it, checked-out branches included.
- A refspec with no `:` writes no local branch. Only an unexpanded word after the remote could hide a `:`.
- The same applies to `git checkout -- "$f"` and `git stash push -m "$m"`. Those already change the target, but the report would name another session's branch.

**4. LOW: `afterGroup` widens what counts as a ref write** (`readForkCommands`)
- In `x=$(mktemp); cd .scratch/r &amp;&amp; git branch -f main`, the `cd` now leaves the directory unknown. The call is no longer treated as a throwaway one, so `main` is matched by name (see 1).
- Before the fix, only the group's own segment was affected. `$((…))` in a leading assignment triggers it too.
- F13's proposal asked for this. It matters here because of finding 1.

I found no broken caller of the changed signatures (`splitShellSegments`, `acceptReview`, `judgeForks`, `auditClusterRound`, `auditFixRound`), and no added test that passes with its defect in place among those the parent red-checked.

Tool calls: none. Throwaway repositories: none created.

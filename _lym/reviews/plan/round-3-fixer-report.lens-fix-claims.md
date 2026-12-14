```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims that the fix added or rewrote in cards 4, 7 and 8 against the code at HEAD and against git's behaviour.

**no findings**

What held:

- **Card 4, the mark.** Every local own-branch move goes through `moveOwnRef` with a `hostRunReason` prefix: commit, reset, reset undo (`hostgit.go:211,282,311`) and merge-in (`hostmerge.go:404`).
- **Card 4, webster's reset.** `webstercli/reset.go:216` calls `HostResetOwnBranch`, which calls `ResetMoving`, so its moves carry the mark too.
- **Card 4, the pair read.** The `LoadConfig(ConfigDirs(l))` then `NewTopology(cfg).PairOwnBranch` wording matches `hostreset.go:19-23`.
- **Card 7, the reset forms (git 2.53.0).**
  - `reset --hard HEAD~1 --` and `reset HEAD~1 --` both moved the branch.
  - `--soft` with a path, with or without `--`, and `--hard` with a path each exited 128 with "Cannot do soft/hard reset with paths."
  - `git --git-dir=&lt;store&gt; reset --soft HEAD~1` moved the store's branch. I ran it from the project worktree, not from outside every repository.
- **Card 8, `IsCommit` with the call's options.** `rev-parse --verify --quiet` with `--git-dir` resolved the commit. `gitexec` finds the subcommand past leading global options (`subcommandAt`).

Throwaway repository: `.scratch/gitcheck-fix-claims`, created and removed.

Tool calls:

1. Ran the reset and `rev-parse` forms in the throwaway repository, because the review had marked the bare `--` behaviour as not run.
2. Grepped the non-test ref moves and their callers, because my context lacked `reset.go`'s call and the full set of move sites.
3. Grepped `gitexec`'s argument handling and removed the throwaway repository, because my context lacked `gitexec`.

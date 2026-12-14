```yaml
lens: fix-claims
outcome: reported
```

Restating the task: I checked the factual claims the fix added or rewrote in cards 4, 7 and 8 against the code at HEAD.

**no findings**

What held:
- **Card 4, reflog mark:** `hostRunReason` is the constant in `hostgit.go`, and `moveOwnRef` takes its reason as a parameter. The merge-in fast-forward, the merge conclude (through `HostGit.Commit`), the resets and the reset undo all write the mark.
- **Card 4, pair read:** `LoadConfig`, `NewTopology` and `PairOwnBranch` match how `hostmerge.go` and `hostreset.go` read the pair.
- **Card 8, two-step resolve:** `rev-parse --verify --quiet ':/one^{commit}'` exits 1, while `:/one` resolves.
- **Card 7, trailing `--`:** `reset --soft HEAD~1 --` moves the branch.
- **Card 8, long options:** `--config-env=k=V` and `-c` ahead of `config --get` read the alias. The parenthetical about gitexec matches `subcommandAt` in `internal/gitexec/transport.go`.

Throwaway repository created and removed: `.scratch/gitcheck-fix-claims`.

Tool calls:
1. Read `moveOwnRef` and searched for the host commit writers, because my context lacked `destroy.go` and the merge conclude path.
2. Ran git checks in the throwaway repository (commit-text search, soft reset with a trailing `--`, alias reads), because my context had only other sessions' reports of this behaviour.
3. Removed the throwaway repository.

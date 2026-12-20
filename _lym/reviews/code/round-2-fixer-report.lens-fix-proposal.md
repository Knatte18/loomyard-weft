```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals (F1, F2) that the fix carried out as proposed.

**LOW: the F1 Bound sentences in `internal/gaterun/doc.go`, `internal/gatecli/farmdoc.go` and `docs/gate-farm.md` ("a write to a git-ignored path …")**

The proposed wording misses a tracked file that matches an ignore pattern, such as a golden file added with `git add -f`.

- In the caller's worktree git does not treat that file as ignored, so a reader would expect it to come back under "new or changed and not ignored".
- On the farm the tree is a repository that tracks nothing (`lymnet/farmserve/runsession.go:336-337`, `gitstore.InitEmpty` with the caller's exclude lines). The same file is therefore untracked and ignored there.
- `UntrackedFiles` (`internal/gaterun/strayfiles.go:23`, `ls-files --others --exclude-standard`) leaves it out, so an `-update` rewrite of it is dropped with no line.
- A fix would add a clause to each of the three places saying that "ignored" means matched by an ignore pattern, tracked files included.
- This repository has no such file today (`git ls-files -ci --exclude-standard` prints nothing), but the gate also runs other repositories.

No finding on F2. The replacement bullet claims no passing run for the three flows, and the `-run` call it gives selects those three.

Tool calls (no throwaway repository created):
1. A grep of the farm tree's ignore handling and of `UntrackedFiles`, because my context did not show how the farm repository gets its excludes.
2. `git ls-files -ci --exclude-standard`, because my context did not show whether any tracked file matches an ignore pattern.

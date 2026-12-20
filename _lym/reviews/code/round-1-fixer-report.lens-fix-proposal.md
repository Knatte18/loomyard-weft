```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check of the F1 change to the last bullet of `## Left as they are` in `_lym/landing/summary.md`.

no findings

I looked for a case where the proposed change is wrong and found none:
- **"Each build a hub and no pair":** this holds for the farm test, whose `pairFarmMachine` pairs an SSH machine and adds no worktree pair. It holds for the board test too.
- **"Would save about one git call":** this agrees with the first bullet's cost for one hub copy. `WriteShortname` only writes a file, so merging saves no further git call there.
- **Coverage:** together with the first bullet, the parent's grep shows every `CopyHub` test that was not folded is now named.

Tool calls (1 of 6):
- Read `WriteShortname` in `internal/fabricengine/shortnamebinding.go`, because my context did not show whether it runs git.

No throwaway repositories created.

```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals behind F1 and F2 (fix-proposal lens).

**LOW: `gitTagListsOnly` in `cluster.go`, the list-mode exemption F1 proposed (predates this change)**

A list-mode word does not prove list mode when an unquoted word before it can expand to nothing.

- **Case:** `git tag --format $ZZ -l v9`, with `ZZ` unset in the command.
- **What the audit sees:** `--format` skips `$ZZ` as its value, `-l` sets `listMode`, and the call passes despite `$ZZ` being in `splitting`.
- **What happens:** the shell drops `$ZZ`, so git reads `-l` as the format string. In a throwaway repository on git 2.53.0 the command exited 0 and created tag `v9`.
- **Scope:** the pre-change function at `9f75b6735` also passed it (`-l` set list mode and `--format` skipped `$ZZ`), so the fix did not introduce or worsen it. It is contrived, and by the rubric's scope rule it may not need action.

**Otherwise the proposals hold:**

- **F1, split words in list mode:** git 2.53.0 refused every attempt to add a write to a list-mode call (`-d`, `-f`, `-a`, `-m` and `--no-list` beside `-l`, `-n`, `--contains`, `--merged` or `--points-at`), and no tag changed.
- **F2 wording:** I found no case against it.

I created `.scratch/gitcheck-fix-proposal` and removed it.

Tool calls:

1. Throwaway-repository run of list-mode calls with write options added: my context had no real git behaviour for these.
2. The empty-expansion run, `git show 9f75b6735:internal/burlerengine/cluster.go` and the repository removal: my context lacked the behaviour and the pre-change function.

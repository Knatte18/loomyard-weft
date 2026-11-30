```yaml
lens: fix-claims
outcome: reported
```

Fork task: the fix-claims lens. I checked whether the factual claims the fix added or rewrote hold against the code at HEAD.

1. **MEDIUM**, card 2, the `TestCloneReset_CountsTheEditorFilesAsLyms` paragraph. The text says that with the builder unset "the same clone refuses naming them as work". It would not name the two files. With no builder `lymWrittenInPrime` lists no written paths, and `ignoredWork` reports a wholly ignored directory as one entry ending in a slash (`internal/fabricengine/clone.go:1156-1157`, the doc comment "A wholly ignored directory is one entry ending in a slash"). On a prime that ignores `/.vscode/` and holds only those two files, the refusal names `.vscode/`, not `.vscode/settings.json` and `.vscode/tasks.json`. This is the same mechanism behind the review's unraised `IgnoredFilesBesideTheOnesLymWrites` note.

2. **LOW**, cards 8 and 11, the added clause "`runRule`, whose phase case returns a read error at once, with no rollback and no regeneration / no teardown (`internal/fabricengine/executor.go`)". This is not quite true. A read error made up only of field transport failures is recorded in `snapshot.ReadFailures` and the flow goes on (`executor.go:138-141`, `recordTransportFailures`). Only any other error returns at once. The conclusion still holds for a non-transport error, but the sentence states an unconditional behaviour the code does not have.

Claims checked that hold:
- `seed` returns before `RegenerateHubWorkspace` for a pair that is no beam (`internal/ideengine/spawn.go:132-135`).
- `internal/heddleengine`'s dependency closure holds no `internal/fabriccli`.
- The pull subtest commits `moved.txt` (`worktreeseam_integration_test.go:430`).
- `judgeWarpLeftover` returns `*ErrRemoteLeftover` (`remoteleftover.go:236`).
- `ErrWarpBindingMismatch` is an `errors.Is` sentinel (`codebinding.go:24-25`, `:159`).
- The text `commit parent branch record: %w` and the read wrap at `add.go:729-731` both exist.
- `SetAddFailAfterWarpHookForTest`'s only caller is `verbs_regenerate_integration_test.go`.
- `teardownHub` with a nil cause returns `cause`, and wraps it with `%w` on failure (`clone.go:1309-1322`).

Tool calls:
- I read `spawn.go:125-148`, `go list -deps` of heddleengine, `worktreeseam_integration_test.go:424-440` and the `ErrRemoteLeftover` sites. My context had the grep hits for these but not the bodies or the dependency list.
- I grepped `ErrWarpBindingMismatch`, `judgeWarpLeftover` and `storeWorkOriginLacks`/`ignoredWork`. My context lacked the binding sentinel, which function owns line 236, and how an ignored directory is listed.

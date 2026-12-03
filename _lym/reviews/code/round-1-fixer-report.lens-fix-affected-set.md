```yaml
lens: fix-affected-set
outcome: reported
```

Scope: rerun the set-premise searches of the fix (stale "any drift judge" wording, `judgeAskCopies` callers, `judgeAskSeedPrefix` uses, other fixtures that reach `Changes`).

No findings.

- `judgeAskCopies` has one caller, `judgesnapshot.go:314`, and it passes the new `snapshotHead` argument.
- `judgeAskSeedPrefix` is now used only in `judgeparent.go` (the definition and `judgeAskSeed`). `judgesnapshot.go` no longer uses it, so no site still exempts by prefix.
- No file under `internal` or `docs` outside the edited ones still describes the exemption as covering every drift judge's asks or the whole `_lym/kept/asks` directory. The remaining "drift judge's" hits describe the ask itself, not the exemption.
- Other packages that touch the judge snapshot: `shedrecipe`, `shedarbiter`, `loomcli/driftwiring.go`, `envkit`, `shedworktree`, `battencli`. They use real or not-found `FileAt` seams; none builds a fake that errors on an unknown records head, as `commitStore` did. `envkit.go:857` returns not found. I did not open `shedworktree_test.go` or `battencli/wire_seams_test.go`, and `loomcli/driftwiring.go` uses `AnchoredFileAt`, which reads a real git head.

Unchecked: F2, F3, F5 and F6 have no set premise, so I reran no search for them. The `driftengine` package passes with the fix in place.

Tool calls:
1. grep for `judgeAskCopies`, `judgeAskSeedPrefix`, the stale wording and `_lym/kept/asks` over `internal` and `docs`. My context holds only the files the fixer read, not the rest of the tree.
2. grep for other packages that reach `Changes` or `TakeJudgeSnapshot`. My context did not show whether any of them carries a `FileAt` fake that errors.

No throwaway repositories were created.

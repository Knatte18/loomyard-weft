```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens — for each critical behaviour the diff adds, name the test that would fail if it broke, and flag narrow tests that one broad test could hold.

**Per critical behaviour, the test that pins it**

- A failed rename check refuses `begin-batch` before any batch is recorded: `TestBeginBatch_Refusals`, row "a symbol Rename pair whose rename check fails refuses naming the check and records no batch". It asserts that `State.Batches` is empty (`internal/websterengine/beginbatch_test.go`, diff 012 lines 938–962).
- A failed rename check refuses `recover-batch` before any strand starts and leaves the batch record unchanged: `TestRecoverSpawnOrAttach`, row "a batch holding a symbol Rename pair whose rename check fails refuses before any strand starts". It asserts `!spawned`, `PrepareCalls == 0` and that the terminal failed record is unchanged (`internal/websterengine/recoverbatch_test.go`, diff 012 lines 1078–1105).
- A failed rename check stops a Weaver row before any strand starts and runs from the worktree root: `TestRun/AFailedRenameCheckStopsTheRowBeforeAnyStrand` (`internal/weaverengine/run_test.go`, diff 010 lines 702–727).
- A local override cannot set the shell-command key `rename_checks`: `TestLoad_InvalidFailsNamingKey`, row "local override holding rename_checks" (`internal/languageconfig/config_test.go`, diff 006 lines 221–232).
- Checks run in order, stop at the first failure, quote the output's tail, and refuse when a command cannot run to an exit, wrapping its cause: `TestCheckRenameTools` (`internal/languageconfig/renamecheck_test.go`). The expected values are literals, so the test is not tautological.
- The real shell run reports the working directory, the exit code and standard error: `TestRunRenameCheck` at tier 1 (`internal/languageconfig/renamecheck_run_test.go`).
- A batch holding a symbol pair proceeds when its checks pass, and the checks run from the worktree root: `TestBeginBatch_Refusals`, row "...whose checks pass from the worktree root passes the check".
- A batch holding only file pairs runs no check: `TestBeginBatch_Refusals`, row "a file Rename pair ... runs no rename check". Its runner calls `t.Errorf` if it is invoked.
- `language.rename_checks` reaches Webster's begin and recover dependencies: `TestWireHub_LanguageSkills` (`internal/webstercli/wiring_test.go`).
- The Weaver runner wiring, which the fix commit 360c37e31 added: `TestWire_EverySeamFilled` in `internal/loomcli/wiring_seams_test.go`. `Rename.Run` is not in `intentionallyNil` there, so a nil runner after `wire()` fails at line 243. `envkit`'s `nilLegal` entry covers only the env kit's own fill.

**Narrow tests**

- `TestRunRenameCheck` and `TestCheckRenameTools` are two tests at different tiers: one spawns a real shell at tier 1, the other uses a scripted runner at tier 0. That split matches the repository's tier rule and is not redundant.
- The engine and Weaver cases are rows or subtests of the existing broad tests, with no new top-level test.

**Findings**

None.

**Tool calls**

1. I read `internal/websterengine/beginbatch_test.go` lines 300–360 and grepped `internal/loomcli/wiring_seams_test.go`. The diff showed the new `ErrRenameToolUnrunnable` assertion without the `proceeds` branch around it, and I needed to know whether the seam test flags a nil Weaver `Rename.Run`.

I created no throwaway repository.

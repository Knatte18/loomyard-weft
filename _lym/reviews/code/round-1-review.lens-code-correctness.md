```yaml
lens: code-correctness
outcome: reported
```

No findings. Every function and branch the diff adds or changes produced the right result on the cases I ran.

**code-correctness list (function or branch: case run, verdict)**
- `languageHomeDirs` (`internal/farmserve/language.go:199`)
  - With no served languages, the loop doesn't run and it returns `nil`. Correct.
  - With Go and .NET served, Go adds nothing and .NET adds `dotnetSharedMemoryDir`. Correct.
  - If two languages share one toolchain kind, the path appears twice. `MkdirAll` ignores the repeat and the test's want-map removes it. Correct.
- `goEnvToolchain.homeDirs` (`internal/farmserve/golang.go:26`): returns `nil`, so nothing is created in the home. Correct.
- `dotnetSDKToolchain.homeDirs` (`internal/farmserve/dotnet.go:32`): returns one slash path. `filepath.FromSlash` turns it into `home/.dotnet/corefx/Runtime/SharedMemory/.dotnet/shm`, the parent of the Goal's `.../shm/session0` that hit ENOENT. Correct.
- `makeWorkDirs` loop (`internal/farmserve/ramroot.go:169-173`):
  - **New run:** `home` was just created by `os.Mkdir` at mode 0700. `MkdirAll` then creates each missing level at 0700 minus the umask, which can only remove bits. So the leaf is 0700 or tighter, never wider. Correct.
  - **Existing contents:** `MkdirAll` never removes or rewrites anything. Correct.
  - **`MkdirAll` failure** (for example ENOSPC): the error goes back to the caller unwrapped, so the caller wraps it. Correct.
- `newRun` when `makeWorkDirs` fails (`internal/farmserve/ramroot.go:148-150`): the error is wrapped and joined with `run.remove()`, so no half-built run directory is left behind. Correct.
- `empty` (`internal/farmserve/ramroot.go:177-191`):
  - **Emptied run:** everything is removed, including `home/.dotnet`, and `makeWorkDirs` creates the home dirs again. Correct.
  - **Removal failure:** it returns before recreating the work dirs. This is unchanged behaviour. Correct.
  - **`makeWorkDirs` failure:** the error is returned to `runsession.go:114`. Correct.
- `checkCleanedUp` home branch (`internal/farmserve/runsession_integration_linux_test.go:118-121`): `home` is still added to `got` before the `continue`, so the entry list compared against `want` stays complete. Correct.
- `checkHomeHoldsOnlyToolchainDirs` (`internal/farmserve/runsession_integration_linux_test.go:192-226`):
  - **Ancestor expansion:** the loop stops at `"."`, because `filepath.Dir(".dotnet")` is `"."`. So every level from `.dotnet` down to `.../shm` is wanted. Correct.
  - **Walk errors:** an error on the root or on an entry goes back up through `WalkDir` and is reported with `t.Errorf`. Correct.
  - **Unexpected file or missing dir:** a stray file shows up as "not wanted or not a directory", and a missing directory as "lacks". Correct.
- `requireDotnetTestPackages` (`internal/gatecli/dotnetfixture_integration_test.go:175-215`), each branch on failure:
  - `--version` exits non-zero: Fatal.
  - The version isn't dotted: Fatal.
  - `nuget locals` exits non-zero: Fatal.
  - The listing has no `global-packages:` line: Fatal.
  - The restore fails: Fatal.
  - No `Skipf` is left. The only skip comes before the call: the `exec.LookPath("dotnet")` check in each caller (`dotnetfixture_integration_test.go:46-49`, `farmdotnet_integration_linux_test.go:173-176`, `redfirstdotnet_integration_test.go:39-42`). Correct.
- The runner keeps the server's own user. `runner.go` sets no Credential, UID mapping or clone flags, so the run's `dotnet` owns the 0700 directories the server creates. Correct.

**Findings**

None.

**Tool calls**
1. Read `dotnetfixture_integration_test.go:172-200` and grepped `runner.go` for a UID change. My context lacked the version-parse and listing-parse branches of `requireDotnetTestPackages`, and whether the runner switches user.
2. Grepped `internal/farmserve` for every non-test writer of the run's home path. My context didn't show whether any code other than `makeWorkDirs` creates or clears the home.

I created no throwaway repositories.

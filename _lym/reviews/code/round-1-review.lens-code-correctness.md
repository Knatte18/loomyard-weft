```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens on the stub-setup refactor of `TestAttachLine_EndsOrKeepsTheShellByAttachStatus`.

**What I checked, branch by branch**

1. Setup loop, the `dirPresent: true` case ("a stub exiting 0 ends without the shell"). The test makes a fresh `root` from `t.TempDir()`, then `paths[0] = {root/"pair dir", root/"lym stub"}`. `Mkdir` creates the directory, and `WriteFile` writes `#!/bin/sh\nexit 0\n` at mode 0755. `os.WriteFile` closes the file before it returns. Correct.
2. Setup loop, the `dirPresent: false` case ("exiting 3 with the directory absent"). `Mkdir` is skipped, so `paths[1].dir` is a path that does not exist and the stub is still written. The subtest's `[ -d dir ]` test then fails and the line takes the exit-0 branch after printing the status, as `wantStatus: true`, `wantKeptShell: false` expects. Correct.
3. Setup loop, the "removed during the wait" case. `tt.stub(paths[3].dir)` gets the same `dir` the subtest later passes to `attachLineWaiting`, so the `rmdir` targets the directory the line polls. Correct.
4. Setup failure paths. A failed `Mkdir` or `WriteFile` calls `t.Fatal` in the parent before `t.Parallel()`. The parent ends with no subtests started, and `t.TempDir` cleanup removes the roots made so far. Nothing is left in a bad state. Correct.
5. Skip path. `exec.LookPath("bash")` fails and `t.Skip` runs before any write and before `t.Parallel()`. That matches the old behaviour, apart from when the test goes parallel. Correct.
6. Where `t.Parallel()` sits. Go holds every top-level test that has called `t.Parallel()` until each top-level test has run up to its own `t.Parallel()` call or returned. So no sibling top-level test runs its parallel part while this setup runs. `TestLauncher_OpenRunsTheChosenCommandLine` forks `sh` only after its own `t.Parallel()`. `TestMain` (`tmuxkit.Main`) runs `m.Run` with a process snapshot and starts no forking goroutine during the tests (tmuxkit.go:126-155). No fork can overlap a stub write. Correct.
7. Subtest loop capture. `dir, stub := paths[i].dir, paths[i].stub` is declared inside each iteration, and `tt` and `i` are per-iteration under Go 1.26 (`go.mod` `go 1.26`). Each parallel subtest uses its own case's paths. Correct.
8. Lifetime of the parent's `t.TempDir` while parallel subtests run. A parent's cleanups run only after all of its subtests, parallel ones included, have finished. The stubs and directories exist for every subtest's whole run. Correct.
9. Each subtest body (`bash -c attachLineWaiting(stub, dir, ...)`, then the two `Contains` assertions) is unchanged and still checks the status and the kept-shell echo against each case's `want` fields. Correct.

**Findings:** none.

**Tool calls**
- Read `internal/testkit/tmuxkit/tmuxkit.go` `Main` (lines 126-155), to rule out a background goroutine forking during the pre-parallel setup. The manifest showed only the `TestMain` wrapper.

I created no throwaway repositories.

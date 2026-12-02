```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I traced each function and branch the diff adds through a concrete input and found one LOW. Nothing in the setup code is wrong.

**Per function or branch, the case I ran:**
- **`seedAccountHome`, success on Linux:**
  - `gitkit.HermeticGitEnv` has already created the process run directory through `lymtemp.CreateTemp`. `lymtemp.MkdirTemp("home")` reuses it through `processRun`, giving `<run>/homeNNN`.
  - It writes `.claude-account1/.credentials.json` holding `{}` and sets HOME to that home.
  - `tmuxkit.Main` then calls `lymtemp.Dir()` and gets the same run directory, so XDG_STATE_HOME is that directory.
  - Correct.
- **Order inside `TestMain`:**
  - Between `seedAccountHome` and `tmuxkit.Main` only `tiergate.Selected()` and the `spawnPairPush` assignment run, and neither reads the registry.
  - The registry is read only during `m.Run`, once both variables are set.
  - Correct.
- **First registry read on auto, with an empty `<run>/lym/claude-accounts` registry:**
  - `seedNumbers` lists the new home. `.claude-account1` gives suffix `1`, so the number is 1. It is a directory, and no `.claude` exists for it to resolve to, so the registry gets `[1]`.
  - `registeredAccounts` names config dir `<home>/.claude-account1`. The machine's letter map is empty, because the state directory is the run directory, so letter A maps to 1 and account 1 is a candidate (`accountletters.go:71-76`, `114-129`).
  - `loggedIn` on Linux and Windows only stats `.credentials.json`, and on darwin only the directory, so `{}` passes.
  - The pick takes account 1. Correct.
- **Windows:**
  - `claudeHomeDir` reads the HOME variable before `os.UserHomeDir` (`audit.go:142-147`), so it gets the seeded home.
  - The registry sits under LOCALAPPDATA, which `setTempEnv` points at the run directory on Windows.
  - Correct.
- **Tests that override HOME:**
  - `TestResolveWorktreeAccount_WritesOrRefusesTheRow` and `TestReadAgentActivity_ReadsLiveRunsAndTheWaitMarker` set HOME with `t.Setenv`, which restores the seeded home afterwards.
  - Both are non-parallel top-level tests, so parallel tests resume only after they finish.
  - Correct.
- **The `refusesReexec` path in `tmuxkit.Main`:** `lymtemp.Remove()` deletes the run directory, and the seeded home with it. Correct.
- **Error branches** (`MkdirTemp`, `MkdirAll` and `WriteFile` fail, or `Setenv` fails):
  - Each error comes back wrapped with what failed, except `Setenv`'s, which comes back bare and still says what failed.
  - `TestMain` prints `battencli: <err>` and exits 1, so no error is swallowed.
  - The run directory `HermeticGitEnv` created is left behind (see the finding).

**Finding:**
- **LOW, design.** `internal/battencli/testmain_integration_test.go:80-83`: when `seedAccountHome` fails, `TestMain` exits with `os.Exit(1)` without calling `lymtemp.Remove()`.
  - The run directory `HermeticGitEnv` already created, with its locked `run.lock`, stays behind until a later start's sweep finds its owner dead.
  - Evidence: `tmuxkit.Main`'s doc (`internal/testkit/tmuxkit/tmuxkit.go`, the comment above `func Main`) says a failing setup path removes the run directory "so a refused process leaves nothing behind".
  - Fix: call `lymtemp.Remove()` before `os.Exit(1)` on that branch.

Tool calls:
1. Grepped `accountletters.go` for `accountContext` and `hubCandidates`: my context did not show how hub letters map registered accounts to candidates.
2. Read `accountletters.go:55-140`: to confirm the default A→1 mapping with no hub list and an empty machine map.

I created no throwaway repository.

```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs. None of them is wrong.

| # | Function / branch | Case run | Verdict |
|---|---|---|---|
| 1 | `innerShellEnv` (`internal/tenting/shelllevel.go:17`) | Two calls | Correct. Each call returns a fresh map `{SHLVL: "1"}`, so no two confinements share or mutate one map. |
| 2 | `forAgent` when `boltDir == ""` (`internal/tenting/tenting.go:473-475`) | `boltDir=""` | Correct. It returns `Confinement{Tenter, Env:{SHLVL:1}}`. |
| 3 | `forAgent`'s later error returns (`tenting.go:480-575`) | The grants read fails | Correct. It returns `Confinement{}` with nil `Env` and the error. Every caller checks `err` before touching `Env` (`tentaccount.go:239`, `machine.go:378`). |
| 4 | `forAgent` success path | `boltDir` set, policy read | Correct. The `Env` made at `tenting.go:473` is never reassigned later in the function. |
| 5 | `tentConfinement` (`internal/shuttleengine/tentaccount.go:242-256`) | Nil reader, nil `resolve` (`account.Env` nil), `ShimDir` set, `dotgit.Read` failing | Correct. `env` aliases `confinement.Env` = `{SHLVL:1}`. `maps.Copy` from a nil source does nothing. Writing `WorktreeEnv` and `GitShimDirEnv` mutates the same map, so dropping `confinement.Env = env` is correct. The `CodeStoreEnv` key is skipped when `dotgit.Read` fails. |
| 6 | `tentConfinement` with `withoutAccountVariables` | Inside a tent, account vars set to `""` | Correct. The `""` values still mean removal in `LineWithEnv` and `Argv`, and `SHLVL` is untouched. |
| 7 | `tentConfinement` merge order | A reader or account that names `SHLVL` | Correct. A caller's own value overrides the shell level. That is the documented order: AgentConfinement's answer, then the engine's variables, then the account's. |
| 8 | `codeRunConfinement` via `tentConfinement` | Code run, `ShimDir=""` | Correct. `Env` = `{LYM_WORKTREE, PATH, SHLVL:1, LYM_GIT_SHIM_DIR:""}`. This matches the updated `TestCodeRunConfinement` want (`tenter_test.go:462`). |
| 9 | `checkTenterStart` → `LineWithEnv` (`paneline.go:41-59`) | `Session=true`, `Env` holding `SHLVL=1` | Correct. The words come out as unsets, then `LYM_TENTED`, `TMPDIR`, sorted assignments with `'SHLVL=1'` after `LYM_WORKTREE` and before the PATH prefix word, then `sh -c`. This matches `tentVars`. `Unwrap` reads `'SHLVL=1'` back as one more quoted word. |
| 10 | `operatorLaunchInTenter` (`internal/claudecli/machine.go:382`) | `launch.TentEnv` nil | Correct. `maps.Copy(nonNil, nil)` does nothing and `Env` keeps `SHLVL=1`. |
| 11 | `operatorLaunchInTenter` | `launch.TentEnv={ENGINE_QUIET:1}` | Correct. `Env` = `{SHLVL:1, ENGINE_QUIET:1}`. `Argv` (`tenting.go:742-770`) clones it, merges in `inside`, adds `LYM_TENTED` and `TMPDIR`, and emits `env … ENGINE_QUIET=1 … SHLVL=1 claude`. |
| 12 | `operatorLaunchInTenter` when `Env` is nil | Only reachable if `AgentConfinement` returned nil `Env` with a nil error | Correct today: no such path exists (rows 2-4). `maps.Copy` into a nil map with a non-empty source would panic. That is the never-nil contract the `ForAgent` doc now states, so it is not a defect. |
| 13 | `operatorLaunchInTenter`, kernel-unenforced and no-tenter paths | — | Untouched. They return before line 382. |
| 14 | Bash rule the fix relies on | bash 5.3, socketpair stdin, `SHLVL` unset, `0`, `1`, `2`, direct and through dash | Correct. Unset and `0` read `~/.bashrc`; `1` and `2` do not, including bash started under dash. `SHLVL` is not in the policy's `env.keep` (`grants.yaml:425`), so tenter drops it and the explicit `SHLVL=1` is what reaches bash. |
| 15 | `TestAgentPolicy_ABashOnASocketReadsNoStartupFileOfTheUser` (`agentpolicy_hub_linux_test.go:189-231`) | Without the fix | Fails, as it should. With `SHLVL` unset, bash on the socket opens `$HOME/.bashrc`. If the open is denied, stderr names `.bashrc`. If it is readable, stdout carries `the startup file ran` and the `stdout != "ran\n"` check catches it. |
| 16 | Same test: `.bashrc` placement and cleanup | — | Correct. The file is written after `confineTaskStart` sets `HOME` to a `t.TempDir()`. Both socket ends are closed in `t.Cleanup`. `SOCK_CLOEXEC` does not stop `exec.Cmd` from duping the socket onto fd 0. |
| 17 | `TestOperatorLaunchInTenter` loop (`machine_test.go:54-58`) | `err != nil` | Correct but noisy. It reports the same error once per want (three times), naming each want. That is a reporting nit, not a defect. |

Findings: none.

One assumption is not verified here: tenter is an external binary, so its passing the caller's stdin through to the program could not be read in this repository. If it swapped stdin for something else, the new test would pass without the fix. The change description says the test fails without the fix.

Tool calls:
1. grep of `internal/testkit/lymbin` and `cmd` for tenter's stdin handling, plus the home grants in `grants.yaml`. My context lacked whether tenter passes stdin through and whether the policy grants `~/.bashrc`, which row 15 depends on.

Throwaway repositories created: none.

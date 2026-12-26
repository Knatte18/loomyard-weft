```yaml
lens: code-correctness
outcome: reported
```

Task: review the correctness of the code this diff changes (lens code-correctness). I traced the code by reading it and ran nothing.

**Functions and cases**

| Function or branch | Case run | Result |
| --- | --- | --- |
| `hasCurrentRestore` | lock file present | correct |
| | no `obj` | correct, false |
| | assets file older than the project | correct, false |
| | assets file with an `Error` log entry | correct, false |
| | no `logs` key | correct, true |
| | malformed JSON | false, but this is never reached, because the walk fails first (F2) |
| `worktreePackages` | no project | correct, no error |
| | two unrestored projects | correct, both named in the error |
| | truncated assets file | wrong once it reaches `placeTier` (F2) |
| `UnrestoredError.Error` | one project and several | correct |
| `RestoreProjects` | empty list | correct |
| | A references B | correct: B is skipped if its assets file was rewritten, else restored itself |
| | first restore fails | correct, stops and returns the error |
| `restoreProject` | exit 0 with no changes to the assets file | correct, the touch makes it current |
| | `ErrWaitDelay` | correct, treated as success |
| | program missing | correct, error returned |
| | bound passes | misreported (F4) |
| | exit 0 with no `obj/project.assets.json` beside the project | wrong cause and way forward (F3) |
| | project edited during the restore, or dated in the future | wrong (F5) |
| `restoreFailure` | no error line, repeated lines, empty output | correct |
| `farmDependencies` | restore succeeds, then a second read | correct |
| | restore fails | correct, wraps both errors |
| | over the frame cap | correct, unchanged |
| `placeTier` error branch | cancelled | correct, code 1 |
| | unrestored and pinned | correct, refused |
| | unrestored under auto | correct, runs here with the cause |
| | unrestored and the row kept off | wrong (F1) |
| | other read error and pinned | wrong (F2) |
| `execution.restoreProjects` | zero `farmDependencies` | correct, takes the default |
| | several tiers after a failed restore | the restore repeats per tier (F6) |
| `errorLines`, `addErrorLine` | empty log, no error, indented duplicate, exactly 12 lines | correct |
| | 13 distinct lines, all repeated in the summary | correct, ends with the last 12 |
| `tierFailedRun` | empty log | correct, nil |
| `vstestCounter` `handle`, `startInvocation`, `Unparsed` | no tests and no errors | correct, nil |
| | tests counted | correct, nil |
| | second invocation | correct, reset |
| `gateEnv`, `withDotnetSwitches` | nil base, inherited `=1` | correct |
| `gateSetEnvNames` | nil inputs | correct |
| dotnet row, `NuGetAudit=false` | rendered with no placeholder | correct |

**Findings**

**F1. MEDIUM, design, `internal/gatecli/farmchoice.go:150`**
- **Summary:** After a failed restore, a run whose language row this machine keeps off runs on this machine.
- **Case:** `keptOff` is `["dotnet"]`, the host is auto and the restore fails. `farmPinned()` is false, so `placeTier` returns only a cause, and `placeRun` runs the tier here.
- **Evidence:**
  - `noLocalCandidate` (`farmchoice.go:333`) counts a kept-off row as waiting for a peer.
  - `placeRun`'s doc says such a run "never takes local slots once it may leave the machine".
  - `internal/gatecli/farmdoc.go:111` says "a call that waits on peers alone is refused".
- **Fix:** test `e.noLocalCandidate()` in place of `e.farmPinned()`, and update the function's doc.

**F2. MEDIUM, design, `internal/gatecli/farmchoice.go:148-153`**
- **Summary:** A pinned call still runs here when a lock or assets file cannot be read.
- **Case:** `obj/project.assets.json` is truncated, as after a killed restore. `worktreePackages`' walk returns the `readJSON` error before it checks the projects (`lymnet/farmcaller/dependencies.go`, assets case). That error is no `UnrestoredError`, so nothing is restored and the pinned call gets a local placement. This is fault 2's symptom by another route, and a restore would probably cure it.
- **Fix:** treat an assets file that does not decode as no restore result, so that its project is restored. An unreadable lock file should refuse a pinned call.

**F3. LOW, design, `lymnet/farmcaller/nugetrestore.go:71`**
- **Summary:** A restore that succeeds but leaves no assets file at `<project>/obj` is reported as a failed one, with a way forward that cannot help.
- **Case:** a project with `UseArtifactsOutput` or a moved `BaseIntermediateOutputPath`. `dotnet restore` exits 0, `os.Chtimes` fails, and the pinned call is refused with "run `dotnet restore` in the worktree, and fix what stops it". Running it changes nothing, so the refusal is permanent.
- **Evidence:** `nugetrestore.go:71-73` and `farmchoice.go:712`. That MSBuild moves the file in these set-ups is from general knowledge, not tested here.
- **Fix:** give this case its own message, saying that the farm needs `obj/project.assets.json` beside the project or a lock file.

**F4. LOW, design, `internal/gatecli/farmchoice.go:760`**
- **Summary:** A restore stopped by the 10-minute bound is reported as `signal: killed`, with no mention of the bound.
- **Case:** a stalled feed. The context kills `dotnet`, `cmd.Run` returns the kill's exit error, and the refusal adds the whole output when no line states an error.
- **Evidence:** `nugetrestore.go:65`. The sibling path does name its bound, in `boundFallback` in `farmattempt.go`.
- **Fix:** when `ctx.Err()` is `DeadlineExceeded` and `e.ctx.Err()` is nil, say that the restore took longer than the bound.

**F5. LOW, design, `lymnet/farmcaller/nugetrestore.go:70`**
- **Summary:** Stamping the assets file with the time after the restore can mark a stale result as current.
- **Case:** an agent saves the project file while the restore runs. `now` is later than that save, so `hasCurrentRestore` returns true and the farm gets the old package list. In the opposite case, a project file dated in the future stays unrestored after every success.
- **Fix:** read the project file's modification time before the restore. Afterwards set the assets file to that time only when the assets file is older. Never move its time backwards.

**F6. LOW, design, `internal/gatecli/farmchoice.go:709-716`**
- **Summary:** A failed restore runs again for every later tier of the same call.
- **Case:** auto host, tier0 and tier1, feed unreachable. Each `placeTier` repeats the restore, each time bounded at 10 minutes, and prints its cause again before running here.
- **Evidence:** nothing on `execution` keeps the failure, while `dependencyCause` and `worktreeToolchain` beside it are read once per call.
- **Fix:** keep the failed restore's error for the call and return it for later runs.

**Tool calls**
1. Read `noLocalCandidate` and the dependency bar in `farmroute.go`. My context had their callers but not the definition, which F1 needs.
2. Read `lymnet/spawn`'s `Command` and `Run`. My context lacked how they return a killed process's error, which F4 needs.

I created no throwaway repository.

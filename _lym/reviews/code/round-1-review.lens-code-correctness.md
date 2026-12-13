```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes, ran one concrete case through each, and checked the results against tenter's verb at 6fcfd55.

**List: function or branch, the case run, verdict**
- `gitCommandLine`, off Linux, `LYM_TENTED` set, or the registration directory missing: returns `git` and argv, not frozen. Correct.
- `gitCommandLine`, start registered, `lymBinary` returns `ErrTestBinary`: git runs directly. Correct.
- `gitCommandLine`, start registered, `lymBinary` fails: the call fails before any spawn, with the wrapped error. Correct, as designed.
- `gitCommandLine`, start registered, binary found: the command is `&lt;lym&gt; tenter freeze -- git &lt;argv&gt;`. Because the verb sets `SetInterspersed(false)`, git's own flags reach git. Correct.
- `startRegistered`: correct in every case I ran.
  - Directory missing: false.
  - Empty directory, or one holding only `lock` and `*.sock`: false.
  - Holding `x.json`: true.
  - Holding `x.json.tmp`: false. tenter renames that file into place under the lock, so this is correct.
  - Path is a file (ENOTDIR) or unreadable: true. The verb then refuses with 125 at `lockRegistrations` or `readRegistrations`. This is fail-closed, as the summary says.
- `registrationDir`, `XDG_RUNTIME_DIR` empty or relative: falls back to `/run/user/&lt;uid&gt;/tenter`. This matches tenter's `registrationDirectoryPath` (`cli/registration.go:48-57`). Correct.
- `FreezeRefusedError.Error`, empty stderr and `Args` nil: renders `git : not run, …`. Cosmetic only. Correct.
- `runAttempt`, local path, start matched, git exits 0 or 1: returns the exit code, plus any finding lines the verb printed into stderr. Correct.
- `runAttempt`, verb refuses (stale start, git lock, hold timeout, cgroup failure): exit 125 leads to `*FreezeRefusedError` with exit code -1 and empty stdout. Correct.
- `runAttempt`, git itself exits 125 under the verb: misread as a refusal and its stdout dropped. git does not exit 125 in the subcommands lym runs. Accepted.
- `runAttempt`, remote path, deadline or stall kill while the verb waits on a hold: the SIGKILL of the process group ends the verb. The hold's connection closes, so the watcher's `release` kills the command cgroup and thaws the start (`hold_linux.go:394-397,520-541`). No start is left frozen. Correct.
- `runAttempt`, remote path, kill while git runs under the verb: git inherits the verb's process group, because `commandIn` sets no `Setpgid`, so the group kill reaches git. Correct.
- `runAttempt`, remote path, total hold time before git starts exceeds `stallBound`: **wrong**. See finding 2.
- `runAttempt`, the git start inside the verb fails with EAGAIN: **wrong**. See finding 1.
- `runAttempt`, git killed by a signal (OOM, SIGPIPE) under the verb: the verb exits 128+n, so `runAttempt` returns 137 or 141 where it returned -1 before. See finding 3.
- `runAttempt`, the `ErrWaitDelay` branch with `frozen` and status 125: refusal check applied. Correct.
- `runAttempt`, stdin, extra env and `GIT_TRACE_PACKET`: the verb inherits the pipe and the environment and passes both to git (`commandIn` and `runFreezeCommand` use `os.Environ()`). Correct.
- Nested freeze: a lym hook under the outer git runs gitexec, so a second verb starts inside the outer command cgroup. Its hold request names a cgroup below its peer's, and it joins the live episode. The episode already searched the same git dirs, so the outer git's index.lock does not refuse it (`hold_linux.go:357-383`). It does not deadlock. Correct.
- `TestMain` dispatch: `tenter …` arguments run tenter's command, and its re-exec of `/proc/self/exe` with the freeze role hits the same dispatch. Correct.
- The test's three rows:
  - "StartOverTheRepository": refused, either by the orphaned-start refusal or by a cgroup refusal. It fails if no start matches. Correct.
  - "StartOverAnotherTree": the verb runs git directly. Correct.
  - "InsideATent": fails if the `tenting.Inside` check is removed. Correct.

**Findings**

1. **MEDIUM, design**: `internal/gitexec/gitexec.go:356-363` (`runAttempt` / `runSpawning`). Under the verb, an EAGAIN failure to start git is no longer retried, and it is misreported.
   - The retry in `runSpawning` sees only the start of the lym binary.
   - If git's own start fails with EAGAIN in the no-match path, the verb exits 126 (`freeze_linux.go` `runDirectly`, `command.go` `programFailureStatus`). `runAttempt` then returns exit code 126 with a nil err, so the caller sees "git failed" and no retry happens.
   - In the matched path, the same failure becomes `freezeCgroupRefusal`, exit 125, and a `*FreezeRefusedError` that is not retried either.
   - This contradicts doc.go's "Start retry" section: "A git start refused for EAGAIN is retried a few times."
   - Evidence: `internal/proc/spawnagain.go:19-21` (`IsSpawnAgain` needs a Go `syscall.EAGAIN` error); tenter `cli/freeze_linux.go` `runDirectly` and the `child.Start` failure branch.

2. **MEDIUM, design**: `internal/gitexec/gitexec.go:379-398` (remote path of `runAttempt`). The freeze verb's hold time counts against `stallBound`.
   - The stall timer arms when the verb starts, and the packet trace stays empty until git, started only after every hold, gets the remote's first packet.
   - The verb asks for holds one matched start at a time. Each hold can take up to `holdTimeout` plus `requestWait` (12 s), and each paths request or registration judgement up to 2 s more (`freeze_linux.go` `requestHold`, `judgeByRegistration`; `hold_linux.go:43`; `command.go:163`).
   - With several matched starts whose full checks are slow, the 30 s bound passes before git starts. The call is killed as stalled, retried, and on a second stall returned as a `*GitError` with `Timeout: stallBound`.
   - `IsTransportFailure` counts any `Timeout != 0` as a transport failure (`transport.go:122-124`). `noteHostOutcome` then starts a machine-wide wait on the host (`hostgate.go:162-164`), though the remote was never reached.

3. **LOW, design**: `internal/gitexec/gitexec.go:422-434`. Under the verb, the exit code of a git killed by a signal changes from -1 to 128+signal. `exitStatusOf` maps a signal to that status (`freeze_linux.go` `exitStatusOf`), while before this change `exitErr.ExitCode()` returned -1 for a signaled git. With a start registered, an OOM-killed or SIGPIPE'd git now reads as a git exit of 137 or 141, unlike the same call with no start registered.

**Tool calls**
- `proc.ConfigureGroupKill`, `NoteSpawnAgain`, tenter's `printLine` and `lookUpProgram`: the manifest lacked the group-kill and retry mechanics and where the verb prints.
- `configurePlatformGroupKill` and `IsSpawnAgain`: needed the Linux group-kill signal and the EAGAIN test.
- `IsTransportFailure`, plus a grep for tented-start kinds: needed how a stalled `*GitError` feeds the host gate.

I created no throwaway repository.

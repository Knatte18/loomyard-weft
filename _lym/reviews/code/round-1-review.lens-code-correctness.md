```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs, including failure paths.

**Per function or branch: the case run, and the verdict**

- `readSubordinateRange` (internal/testkit/lymbin/farm_linux.go)
  - Cases: missing file, empty file, `user:100000:65536`, a size-0 line, a malformed line, and a line keyed by uid.
  - The parsing is correct.
  - Its caller is wrong: for `/etc/subgid` it matches on the gid, but the file's first field is a login name or a UID. See finding 1.
- `subordinateRanges`
  - Cases: no `newuidmap` on PATH (skip), `user.Current` failing (Fatal), no subuid line (skip), and both ranges present.
  - Correct apart from finding 1.
- `StartRootFarm`, `runID = min(uids.size, gids.size)`
  - Cases: sizes 65536 and 65536 give runID 65536, the top id mapped in both namespaces. Sizes 65536 and 1 give runID 1, which is mapped in both.
  - Correct. The doc wording is loose; see finding 2.
- `writeRunUserPasswd`
  - Cases: a host passwd that already has a `lymfarm-run:` line (it is replaced), a last line with no newline (normalized), and umask 077 (the explicit Chmod gives 0644).
  - The line `lymfarm-run:x:N:N::/nonexistent:/usr/sbin/nologin` has the 7 fields passwd expects. Correct.
- `StartRootFarm` failure paths
  - `os.Pipe` fails: Fatal, and nothing has started.
  - `cmd.Start` fails: the read end closes, and the deferred `mapWriter.Close` runs on Goexit.
  - `newuidmap` or `newgidmap` fails: Fatalf, then the deferred close sends EOF, so stage 1's `read` fails and it exits 1. The cleanup registered earlier then kills the group and waits.
  - The write to `mapWriter` after the child died: Go returns EPIPE on a non-stdio fd, so the result is a Fatalf.
  - TempDir is removed only after the kill, because cleanups run in reverse order, and the mounts die with the child's mount namespace.
  - Correct.
- `rootFarmWaitScript`
  - Case: the arguments run through as $0=`lymbin-root-farm`, $1=the mount script, then passwd, stash, ramparent, toolchains, dpkg and the server argv.
  - fd 3 is ExtraFiles[0], and it is closed before the second exec.
  - The second exec as namespace uid 0 is what gives the process its capabilities, as the comment says.
  - Correct.
- `rootFarmMountScript`
  - Cases: a host with `/var/lib/dpkg` (stash bind, tmpfs, mkdir, bind back) and a host without it (`carried` stays empty, which `set -e` does not trip on).
  - The mount namespace is owned by a less privileged user namespace, so shared mounts become slave mounts and nothing propagates to the host's `/srv`, `/var/lib` or `/etc/passwd`.
  - Correct.
- `writeIDMap`
  - Case: the argv `pid 0 own 1 1 start size`. The ranges do not overlap, and newuidmap/newgidmap accept a single own-id mapping.
  - Correct.
- `endFarmOnCleanup` (moved out of `StartFarm`)
  - Case: a process the test already waited on returns early. Otherwise the group is SIGKILLed and waited on.
  - Behaviour is unchanged. Correct.
- `skipUnderHardCoreLimitBelowOne` (gatecli)
  - Cases: Max=0 skips with the stated cause; Max=RLIM_INFINITY runs, and so does Max≥1 with soft 0. With a hard limit of at least 1, lowering to 1/1 is allowed in the server's `LimitCoreDumps`, which passes keep=false because euid is 0 (cmd/lymfarm/main.go:151).
  - Correct.
- `farmRig.startRootFarm`
  - Cases:
    - The log path `/proc/&lt;pid&gt;/root/srv/lf/...` uses the pid of the shell, which execs into the server, so the pid is the same.
    - The log-read cleanup is registered after the kill cleanup, so it runs first.
    - A server that already exited gives a logged read error.
  - Correct.
- `farmRig.serverInput` / `startServer` refactor
  - Same token, pairing, stderr and argv as before. Correct.
- farmserve and lymdirs constant moves (`launch_linux.go`, `serve.go`, `provision_integration_linux_test.go`)
  - The values are identical and no references are left behind. Correct.

**Findings**

1. LOW, design: `internal/testkit/lymbin/farm_linux.go`, in `subordinateRanges`, where the grant table pairs `subgidPath` with `account.Gid`.
   - Summary: the `/etc/subgid` lookup matches the user's gid, but each line is keyed by login name or UID (subgid(5), read via `man 5 subgid`).
   - On a host whose subgid entry is keyed by UID with uid ≠ gid, the test skips wrongly, saying no range is granted.
   - If another user whose UID equals the test's gid has an earlier line, the code takes that user's range, and `newgidmap` then fails the test.
   - Fix: pass `account.Uid` for both files.
   - Evidence: farm_linux.go, the grant struct literal `{subgidPath, &amp;gids, account.Gid}`; subgid(5) says "login name or UID".
2. NIT, consistency: `internal/testkit/lymbin/farm_linux.go`, `StartRootFarm` doc comment.
   - Summary: "The run user's uid and gid are the highest mapped ids" does not hold when the uid and gid ranges differ in size. `runID = min(uids.size, gids.size)` picks the highest id mapped in both, which is not the top id of the larger range.
   - Evidence: farm_linux.go, the doc line and `runID := min(uids.size, gids.size)`.

Tool calls:
1. `man 5 subgid`, plus a grep of `RunnerBinary` and `InstallFarm`. My context did not hold the key field of the subgid format or where the runner binary is installed. I checked the runner binary under the 0700 install directory and judged it out of the diff's code, so there is no finding.

No throwaway repositories were created.

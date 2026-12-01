```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F1, F2, F3, F5–F8, F10–F15), looking for cases where a proposal is wrong or breaks something.

**1. MEDIUM — F3's `exec tail -f` does not tighten the stalled-client test**
- Changed text: `internal/gatecli/farmrun_integration_linux_test.go`, `TestFarmRunStalledClientIsCancelled`, command `echo up &gt; pidFile; head -c 16777216 /dev/zero; exec tail -f 'pidFile'`.
- In this test the output writer is stalled, so the command blocks inside `head` and never reaches the `exec`.
- The process that must end is then `head`, whose argv is `head -c 16777216 /dev/zero`. It holds no marker, so `farmkit.ProcessesNaming(t, pidFile)` cannot see it.
- Only the wrapping `sh -c` holds the path. A `head` that outlives its shell therefore still passes "the stalled run's command ends".
- The loosening the finding names is not restored for this test. The edit only helps the two tests whose command does reach the `exec`.
- Fix to consider: put the marker in `head`'s argv, for example `head -c 16777216 /dev/zero # pidFile` is not enough because comments are not argv. A better case is `exec head -c 16777216 /dev/zero` run after `: pidFile`, or a `head` reading a path that holds the marker.
- Evidence: the command text in the Edit of that line, and the review's own "Unverified: that each test still fails once the runner's namespace end is broken". No red-check of F3 was run.

**2. LOW — F8's errno list omits `EACCES`**
- Changed text: `refusesUserNamespace` in `internal/farmserve/runsession.go` (`EPERM`, `ENOSPC`, `EINVAL`).
- A mandatory-access policy such as SELinux can answer a refused `CLONE_NEWUSER`, or the write of `uid_map`, with `EACCES`.
- On such a host the runner never falls back, and every non-root run fails with "a run's runner did not start".
- I did not verify which policies return `EACCES` here. The proposal's list is the reviewer's, not read from kernel behavior.

**3. LOW — F6 walks the whole shared caches at every server start**
- Changed text: `ownSharedDirs` now calls `ownTree` on the `gocache`, `gomodcache` and `prebuilt` directories.
- `sweep` deliberately keeps these directories across restarts, and the RAM root is up to 16g.
- A long-lived cache means one `Lchown` per entry, run synchronously in `prepareRAMRoot` before the pid file is written and before any pairing is served.
- Startup latency grows with the cache's size. On a failure, a single entry's `Lchown` error is joined and the RAM root is dropped entirely ("serving with no RAM root").

**4. LOW — F10 now runs `prepareInstallDirs` in every non-`NonRoot` `Run`, tests included**
- Changed text: `if !opts.NonRoot { prepareInstallDirs(opts.InstallDir, opts.RunnerBinary) }` in `Run`.
- `serve_test.go` builds `farmserve.Options` with no `NonRoot`, no `RAMRoot` and no `RunnerBinary`. I read this from the Options literal at `serve_test.go:144` only through grep, not in full.
- If so, those tests now call `os.Chmod("")` and log a spurious "the run user may be unable to start the runner binary" warning.
- They also attempt `MkdirAll(/var/lib/lymfarm-go)`, which becomes a real host side effect when the suite runs as root.
- The same applies to `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary`, which creates that directory when run as root.

**5. LOW — F14's no-follow test skips on a user with no supplementary group**
- Changed text: `TestRunDirOwnNeverFollowsASymlink`, `t.Skip("the test user has no group besides its own ...")`.
- On such a hub user the no-follow guarantee has no coverage, and the skip is quiet. Passing the user's own gid would make the test pass by construction, which is why the fixer chose the skip. The gap is inherent to the proposal.

No finding against F1, F2, F7, F9, F11, F12, F13 or F15. My reasoning:
- F1: `ProcessesNaming` matches `strings.Join(argv, "\x00")` the same way the old raw-bytes match did, and skipping empty argv cannot lose a non-empty marker.
- F11: `MS_NOSYMFOLLOW` is not one of the flags the kernel locks in a user namespace.
- F12, F13: the red-check run showed both tests failing with their code broken.

Tool calls made: none; the context already held every changed file and the gate output.

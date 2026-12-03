# Gate fixer reply

## Fixed

- Line length at `internal/orchengine/watcher_test.go:408` and `internal/shellguard/rows.go:303`: both comments are split into shorter lines.
- `TestBuildSettings_MatchesGolden` (`internal/shuttleengine/claudeengine`), surfaced by the gate re-run:
  `testdata/settings-golden.json` still held the old computed-rm guard command.
  It was re-rendered with the test's `-update` flag, following commit 9ab1911bf's intended pattern change.
  The test passed in the following gate run.

## Left

- `TestDaemon_PeerGone/ARequestFromAPeerThatExitedAndWasReapedIsRefused` (`internal/creelengine`): the gate still fails on this one test.
  - Observed: the daemon answers `creel: read the peer pidfd of the connection: invalid argument`,
    where the test wants a refusal saying the process exited before its request was read.
    It failed in both gate runs here and in a targeted run with `-count=3`.
  - Likely cause, inferred and not confirmed: `SO_PEERPIDFD` returns `EINVAL` for an already reaped peer on the kernel the tier ran on,
    and `internal/creelengine/peer_linux.go` tolerates only `ENOPROTOOPT`.
    The test run's temp paths are under `/srv/lf/`, so that kernel may differ from this machine's.
  - This branch changes neither `peer_linux.go` nor `peer_linux_test.go`. I did not run the test on the base commit.
  - Left because the fix is outside this task's scope (session colour and the rm guard):
    it needs a choice about how creel treats a peer whose pidfd cannot be read.
  - Ways to clear it: treat `EINVAL` from `SO_PEERPIDFD` as an exited peer and refuse with the exited-before message,
    after confirming the kernel's behaviour; or fix it in a task of its own and run this gate once that has landed.

## Gate

The last `lym gate test --gate darn-write` run failed only on the test under Left.

---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The review's first proposal, running the installed built server with -test-handshake-version one higher, would also hand that flag to the fetched binary's probe, so it would print the same wrong version and never install. The review's own fallback was made instead: the installed file is a shell script that prints another version and exits 0."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "The review proposed handing the second serve a further pairing. The existing second serve, which handed the identical pairing, now hands the pairing naming the third listener instead, so no extra process is started and the swap is observed through that listener's record once the second listener stops."
---

# Round 1 fixer-report

## What changed

Seven commits fix the findings, one per group of findings that share a changed file, and two more follow the self-check.

- F1, F7, F8, F11 (`internal/lymdirs/dirs.go`, `internal/gatecli/pair.go`, `internal/gatecli/pair_integration_linux_test.go`):
  `lymdirs.FarmFetchPrefix` holds the fetch's temporary name prefix.
  The start script takes it as a `fetch_template` value, and the test glob uses the constant.
  Three `TestStartScript` subtests were added:
  an installed server that fails its probe starts the kept previous one;
  an installed server whose probe prints another handshake version is fetched again;
  a first candidate that answers another digest's bytes is deleted and the next candidate is tried.
- F2, F5, F10 (`internal/farmserve/handoff.go`, `cmd/lym/daemonwakeups_test.go`, `pattern/PATTERN-daemon-wakeups.md`):
  `handOff` no longer blocks in `awaitLock`, which is removed.
  After the first `Draining` answer it prints its notice once and keeps handing over, each pass trying the lock first,
  from `handoffRetry` doubling to `handoffDrainCeiling`, eight seconds, while the answer stays `Draining`.
  `server.drain` sets `draining` under the mutex and releases it before the scheduler's drain sends its refusals.
  `internal/farmserve/handoff.go` is on the declared list and has a bullet in the pattern.
- F3, F4 (`internal/gatecli/doc.go`): the script's probe, kept previous server and fetch, the join and drain of a running server, and the bootstrap bound.
- F6, F9 (`internal/farmserve/handoff_integration_linux_test.go`): the handoff socket's mode is checked to be 0600, and a third start of the running server's version, made while it drains, exits 1 naming that the server is ending.
- F12 (`internal/farmlisten/run_test.go`): a bootstrap digest line with no newline gets no answer.
- F13 (`internal/farmserve/serve_test.go`): the held-lock rows record a call of `opts.Probe` and fail when there is one.
- F14 (`internal/farmlisten/server_linux_test.go`): the second serve hands the pairing naming a third listener, and the running server dials it once the second listener stops.
- Gate repair: the comments on `handOff` and in the `gatecli` package doc, which the comment gate found wrapped mid-sentence, were rewritten as one sentence per line.
- Self-check follow-ups: the `Run` doc in `internal/farmserve/serve.go` names the drain-then-join outcome, and the `Long` text of `lym gate farm pair` names the kept previous server.

## Red-checks

Each test below was run through `lym gate test --tier 1` with the code it covers broken, and failed; the code was restored and `git diff` showed only the intended changes.

- `TestHandoff/ASecondStartJoinsItsPairingToTheRunningServerAndExitsLeavingItsLiveRun` (F6): `os.Chmod(path, 0o666)` in `listenHandoff`; failed on the socket's mode.
- `TestHandoff/AHandoffOfAnotherHandshakeVersionDrainsTheRunningServerAndStartsOnceItExits` (F9): `join` refusing on `s.closed` alone; the third start exited 0.
- `TestRun/AHeldLockWhoseHandoffSocketNeverAnswersNamesTheHolder` and `TestRun/AHeldLockWithNoPidFileNamesTheLock` (F13): `opts.Probe` run before the lock; both failed.
- `TestStartScript/AnInstalledServerThatFailsItsProbeStartsTheKeptPreviousOne` (F7): `"$previous"` dropped from the loop; no farm connected.
- `TestStartScript/AnInstalledServerWhoseProbePrintsAnotherHandshakeVersionIsFetchedAgain` (F11): the version comparison replaced by `true`; no farm connected.
- `TestStartScript/AFetchedAnswerThatFailsItsCheckGivesWayToTheNextCandidate` (F8): a `break` after the failed fetch's `rm`; no farm connected.
- `TestRun/ADigestLineWithNoNewlineGetsNoAnswer` (F12): the newline check removed from `serveBootstrap`; the answer was the kept binary.
- `TestServerDialsTheNextCandidateAndFollowsAMovedListener` (F14): `dialer.replace` no longer assigning the pairing; the third listener never recorded a farm.

F1, F3, F4 and F5 added no test beyond the declared list; the daemon-wakeups guard runs in tier 0 and passed.
F2 and F10 have no new test: the review asked for none, and the drain subtest of `TestHandoff` still passes through the new wait.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the `Run` doc in `serve.go` left out the drain-then-join outcome; fixed as proposed.
- fix-consistency, LOW: the `Long` text of `lym gate farm pair` left out the kept previous server; fixed as proposed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.

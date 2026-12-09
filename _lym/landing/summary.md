# Gather pushes per hub into one git push per repository

Each runpusher kept its own interval timer, so every branch of every run in every hub pushed on its own minute and opened its own connection.
The operator reported that the network gateway of a machine running many concurrent runs blocks its GitHub traffic as a brute-force attack,
and asked for fewer pushes.
This change gathers the pushes of a hub into rounds.
Each round sends every branch queued for one remote repository in a single `git push`.
`fabric.push_interval_s` is unchanged, but a push now waits for the next round on the wall clock.
A first attempt waits up to one base interval where it used to push at once, and a later one waits for the first round past its last attempt plus the interval.
A process that opens a round also waits the round window (5 s).

## What changes

- `gitrepo` gains push rounds (`internal/gitrepo/pushround.go`).
  `pushPlainWithRetry`, `PushTag`, `DeleteRemoteBranch`, `DeleteRemoteBranchLeased` and `UpdateRemoteBranchLeased` no longer run `git push` directly.
  Each queues its refspec in the repository's common git dir and takes a round lock.
  The lock holder pushes every refspec queued for one URL in one `git push` and answers each queued push with its own outcome.
  This covers the code repository and the records repository with the board, and tag pushes, remote-branch deletes and leased updates too.
  A landing or teardown push that is needed at once still happens, but joins the round in progress or starts one.
- `runpusher` pushes on the hub's rounds.
  Rounds fall on the wall clock's multiples of the base interval, a first attempt included, so every due pusher of a hub wakes in the same round.
  `recordAttempt` counts the interval from the round, not from the end of the push, so the pushers stay aligned.
  A push-now mark still skips the wait.
- A detached pusher passes the new `--round-window` flag, set in `fabriclayout.PusherCommand` and by the board's `spawnSync`.
  The process then waits `runpusher.RoundWindow` (5 s) once it holds a round lock, so the other pushers' pushes, which arrive spread over a few seconds, queue in time.
  Every other process keeps a zero window and pushes at once with what is queued.

## Design decisions

- **Queue in the git dir, not in a daemon.**
  Pushers are separate processes, so the queue is files under the repository's common git dir (`lym-push-round/`) and the lock is `lym-push-round.lock`.
  A push that waits for the lock may find its answer already written by the holder's round.
- **A refused ref holds back no other ref.**
  Git reports a per-ref line for each ref.
  A ref git shows no line for was up to date, and a ref the remote refused with a non-rejection (a failed lease, for instance) fails with git's line for it and the push's `remote:` lines.
  A ref a remote hook declined is pushed again alone, since a hook that declines one ref declines the whole push.
  A failure with no per-ref line, such as an unreachable remote, fails every ref of the batch.
- **One update per remote ref per round.**
  When two queued pushes name the same remote ref, the second waits for a later round, since git takes one update per ref in a push.
- **A queued push whose source no longer resolves** is answered that failure and left out of the batch.
- **The window is process-wide.**
  `gitrepo.SetPushRoundWindow` is set only by the pusher verb when `--round-window` is passed, so a process that serves one pusher alone sets it.
- **Callers keep their semantics.**
  `PushWithRetry`, the tracking-ref recording and the error types callers inspect are unchanged: a round carries a git error across processes and the caller sees a `*gitexec.GitError` as before.

`PATTERN.md`, `PATTERN-pair-remote`, `PATTERN-daemon-wakeups` and `PATTERN-lym-files` are updated to name the round and its files.
`internal/runpusher/doc.go` and `internal/gitrepo/doc.go` describe the rounds.

## Tests

`TestPushRound_SendsTheQueuedBranchesOfARepositoryInOnePush` in `internal/gitrepo/pushround_integration_test.go`
pushes several owed branches of one repository and checks they go out in one push per round.
`internal/runpusher` tests pin the round timing: the first attempt waits for a round, and the interval counts from the round.
`cmd/lym/gitrepoboundary_test.go` is repinned for the new push sites.
No test pins the hook-declined retry alone, the one-update-per-ref deferral, the unresolvable-source answer or the lease-failure message.

## To check by hand

- No before-and-after push count was measured on a live hub with several runs.
  The motivating figures (38.7 successful pushes per active hour on average, 125 in the busiest hour) come from remote-tracking reflogs and are an undercount.
  Compare the count after this change against them on a machine with several active runs.
- A first push now waits up to one base interval for the next round, and a push that opens a round adds the 5 s window.
  Check that a landing or teardown push is not noticeably slower on a real remote.
- The behaviours listed under no test above are unexercised; try a ref refused by a remote hook and a failed lease against a real remote.

## Merge danger

**Door:** one-way
**Blast radius:** pushers

The door is one-way because the change pushes branches, tags and deletes to remotes,
and because processes of different versions would share the on-disk queue (`lym-push-round/`, `lym-push-round.lock`).
The radius is every pusher and every `gitrepo` push caller, the board's, tag pushes and landing and teardown deletes included,
across `gitrepo`, `runpusher`, `fabriclayout`, the pusher verb and the spawn sites that start it.

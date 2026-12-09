# Gather pushes per hub: one git push per repository each round

A machine running several runs across several hubs pushed each branch on its own one-minute timer, one `git push` per branch.
A gateway read the resulting stream of connections to GitHub as a brute-force attack.
This change keeps the push interval short, so unpushed commits reach origin within a minute or two,
but gathers the pushes: each interval is one round per hub, and each round sends one `git push` per repository,
carrying every branch owed in that repository.

## What changes

**Push rounds in `internal/gitrepo`** (`pushround.go`).
Every plain push (`Push`, `PushBranch`, `PushCommit`, `PushRebaseFree`, and so `PushCoalesced`) now goes through the repository's push round.
It writes its refspec as a small JSON file under `lym-push-round/` in the common git dir, passes the pause gate,
and takes `lym-push-round.lock` there.
The lock's holder reads every queued push, sends all refspecs for one URL in a single `git push`,
and writes each queued push its own outcome, parsed from git's per-ref lines.
Every worktree and process of a repository therefore shares one connection per round.

- A ref git shows no line for was up to date and counts as landed.
- A failure with no per-ref line, such as an unreachable origin, is every ref's outcome, so an unreachable origin costs one connection, not one per branch.
- A ref the remote refused with `[remote rejected]` in a push of several is pushed again alone, and that push decides its outcome.
  A remote hook that declines one ref declines the whole push, so without this one refused ref would hold back the rest.
- A ref refused on the client side (`[rejected]`, non-fast-forward) gets an error carrying its own line and the push's `remote:` lines,
  so the existing classification (`ErrPushRejected`, `ErrPushAuthRefused`, the retry of `(failed)`) reads it as before.
- A round pushing a single refspec returns git's error unchanged.
- Two queued pushes to the same remote ref go out in successive rounds, since one git push takes one update per ref.

`SetPushRoundWindow` sets how long a process that takes the round lock waits for more pushes to queue.
It defaults to zero, so a verb's push (a landing, a teardown, a catch-up) pushes at once.
That push also carries anything already queued, or joins a round another process is collecting.

**Round-aligned pusher timing in `internal/runpusher`.**
`awaitInterval` now waits for the first round at or after the attempt's due time.
Rounds are the wall clock's multiples of the base interval (`fabric.push_interval_s`), so every due pusher of the hub wakes together.
A first attempt also waits for the next round, which it did not before.
Backed-off intervals are multiples of the base, so retries stay on rounds.
The pair's records-then-code order is unchanged: the records push finishes in the records repository's round before the code push joins the code repository's round.

**The round window goes to detached pushers only.**
The `loom pusher` verb gains a hidden `--round-window` flag, and sets the window to `runpusher.RoundWindow` (5 s) only when it is given.
Every start of a detached pusher passes it: `runpusher`'s start, the board's pusher spawn in `boardengine` and `fabricengine`'s detached push.
Due pushers then queue into the same round even though each runs its reads and pre-push check first.

## Design decisions

- The gathering lives at the git-push layer, not in a new hub-level pusher process.
  Each target's pusher keeps its pre-push check, pause and hold handling, landing settlement and ledger entry exactly as they were;
  only when it pushes and how the bytes go out changed.
  This also makes pushes made outside the pushers join the round, with no change at their call sites.
- A round is keyed by the repository's common git dir and the push URL.
  That is the unit one `git push` can serve, since the round's holder pushes from its own checkout and needs the queued commits in its object store.
  A relative local URL is queued as an absolute path for the same reason.
- The window is process-wide, so it is set by a flag the detached starts pass rather than by the verb on every run.
  A process that runs the verb in-process, as a test binary does, would otherwise make every later push of that process sleep the window first.
- Leased updates and deletes (`UpdateRemoteBranchLeased`, `DeleteRemoteBranch*`) and `PushTag` still push alone.
  They are rare, and a lease's result is read by a caller that judges it at once.
- `fabric.push_interval_s` keeps its unit, its default and its meaning as the least time between two pushes of a branch, so no config reinterpretation ships.
- The cost is latency: a commit made just after a round now waits up to one interval before its first push, where it used to push at once.
  A `--push-now` mark still skips the wait.
  A verb's push that queues while a pusher holds the round lock waits out the rest of that pusher's window, at most 5 s.
- The pre-push check's fetches are not gathered; this change covers pushes only.
- No before or after connection counts are claimed. The test pins the property, one push per round for several branches, and does not measure it on a live hub.

## Tests

- `TestPushRound_SendsTheQueuedBranchesOfARepositoryInOnePush` queues three branch pushes behind a held round lock and releases it.
  A pre-receive hook on the bare remote counts one push carrying all three.
  In a second row the hook declines one ref: the remote receives the batch and then each ref alone.
  The two other branches land, and the declined one fails with `ErrPushRejected`.
- `TestRun` gains a row for a first attempt off a round boundary (it waits for the next round).
  The row for a second pusher started within the interval now waits for the first round past the interval.
- `TestStart` and the board's spawn test expect `--round-window` on every pusher command line a start builds.
- `gitrepoboundary_test.go` pins `pushRefspecs` as the round's one git call in place of `pushPlainWithRetry`.

## Merge danger

**Door:** two-way
**Blast radius:** pushes

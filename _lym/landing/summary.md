# Tent: route Bolt board commits and records pulls through the broker

A tented session holds no write grant on the records store's `objects`, `refs` or `logs`, except for the records commit the broker already served.
Its other writes of that store's git failed there:
the Bolt board commits that about 45 callers make through `fabricengine`,
and every fetch or pull of the records store (`Bolt.Pull`, `PullThenCommitWritten`, `PullWeft`, and the replay and realign a rejected push runs).
This change sends those writes to the host through the strand broker's `git` request.

## What changes

- The broker's `git` request takes three more operations: `records-pull`, `board-commit` and `board-pull`.
  `checkGitRequest` and `decideGit` in `internal/strandbroker` admit them for any caller outside the prime.
  A pull takes no field beside its operation, and a board commit takes a message and pathspecs.
  Each is refused while HEAD is off its branch or an operation is unfinished, and a commit whose pathspecs reach a nested repository or gitlink is refused.
- `fabricengine` replaces `InstallTentRecordsCommitter` with `InstallTentHost`, which installs four routes:
  `CommitRecords`, `PullRecords`, `CommitBoard` and `PullBoard`.
  `creelcli.TentHost` supplies them, each sending the broker request of the same name.
- Inside a tent, for the hub's own Bolt checkout, `Bolt.Commit`, `CommitWritten`, `CommitPathsHeld`, `PullThenCommitWritten`, `Pull` and `retryBoltPush` take the host route.
  `Fabric.PullWeft` takes it for the session's own pair's records worktree.
  Every other Bolt checkout and records worktree is written in process, as before.
- `retryBoltPush` moves from `pushclassified.go` into the new `boltpushretry.go`.
  In a tent it asks the host for the board pull in place of its own fetch, replay and realign, and pushes in process.
- A board commit runs in `hostbolt.go` (`ReadHostBoltFacts`, `RunHostBoltOperation`).
  The records pull runs in `runHostRecordsPull`: it fetches the store, moves the records branch to its upstream by compare-and-swap,
  then moves the index and worktree with a two-tree read, and moves the branch back if that move fails.
- `GitAnswer` and `HostGitResult` carry `Skip` and `SkipDetail`, so a board pull the host skipped reaches the tented verb.
- `refuseEmbedded` now words the refusal for a records commit and a board commit alike.

## Design decisions

- The Bolt checkout is the records store's main checkout, where no confined host git opens.
  The board commit and board pull therefore run in the host process through `Bolt`'s own verbs, as every host verb that writes the board does.
  The broker reads their facts without a host git, so `gitFacts` returns a nil `HostGit` for them and `Serve` guards its `Close`.
- Locks cannot cross the broker, so the rule is: the host takes no lock the asking verb may hold across its request,
  and a verb asks for a host operation that takes a lock while it holds none of that lock.
  Records commit, records pull and board commit take no write lock; the verb that asks holds it.
  A board pull takes the push lock and the board write lock itself, so `Bolt.Pull` asks holding neither.
- `PullThenCommitWritten` asks for the pull first, then takes the board write lock and holds it across its writes.
  A write can therefore follow a commit that another writer landed after the pull.
  The pull also records nothing of what it moved in the process's `Mutations`, which the host holds.
- A board commit through `Bolt.Commit` stages every uncommitted file as explicit pathspecs and seeds no git excludes.
- `runBoardPull` compares the board's HEAD before and after the pull, because a host pull leaves `env.rec` unchanged.
- The rules and their tests are written up in `pattern/PATTERN-tent-git-writes.md` (new sections "The board writes and the records pulls" and "The locks across the broker") and `pattern/PATTERN-strand-broker.md`.

## To check by hand

Nothing here ran end to end against a real tent; the unit tests cover the broker's decisions and `RunHostGitOperation` on the records pull's facts.

- `retryBoltPush` in `internal/fabricengine/boltpushretry.go`: in a tent the replay and realign run on the host, and a pull the host skips defers the push.
  Check that this keeps the in-process retry's behaviour for a conflict and for a second rejection.
- `runBoardPull` in `internal/fabricengine/hubpull.go`: a pull the host skips reads as no move, and an unreadable HEAD reads as no move too.
  Check that a hub-side pull never reports a skipped board as up to date.
- `runHostRecordsPull` in `internal/fabricengine/hostrecords.go`: the unit tests cover a fast-forward that keeps uncommitted files,
  a branch ahead of its upstream, and the refusal of a move that would overwrite an uncommitted change.
  The refusals of a branch with no upstream and of a diverged branch, and the undo of the branch move after a failed worktree move, are not covered.
  Run each by hand in a tent.

## Merge danger

**Door:** two-way
**Blast radius:** tent

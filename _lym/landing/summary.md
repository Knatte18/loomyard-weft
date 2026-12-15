# Send tented board commits and records-store pulls through the broker

A session confined by tenter already sent its own records commits to the host through the strand broker.
It still wrote the records store's git itself in two other ways:
- Bolt board commits, which reach the board's git from the board engine, loom, drift, config, hub events, batten, beam and more;
- every fetch and pull of the board or of its own records, which writes refs and objects.

This change moves both onto the host as three new operations of the broker's `git` request.
The `bolt-git-*` write grants stay for now; they can only go once every records write reaches the host.

## What changes

- **New broker operations** (`internal/strandbroker`):
  - `board-commit` takes a message and pathspecs relative to the hub's Bolt checkout, and nothing else.
    It answers the commit it landed in `commit`, empty when the paths change nothing.
  - `board-pull` takes no field. It answers in the new `skip` and `skipDetail` answer fields why the board was left where it was.
  - `records-pull` takes no field. It fast-forwards the caller's own pair's records branch.

  Any caller placed outside the prime may ask for them; the prime stays refused for every git request.
  The rules match the records commit:
  - HEAD must be on the branch;
  - no merge, rebase, cherry-pick or revert may be unfinished;
  - a board commit whose pathspecs reach a nested repository or gitlink is refused.

  The Bolt checkout's branch is the one its HEAD names, and a detached or unborn HEAD is refused.
  A pull that carries any field is malformed, and so is a board commit with allow-empty or with no message or pathspecs.
- **Host side, board** (`internal/fabricengine/hostbolt.go`).
  `ReadHostBoltFacts` reads HEAD, unfinished operations and embedded repositories of the Bolt checkout.
  `RunHostBoltOperation` runs a board commit through `Bolt.CommitPathsHeld` and a board pull through `Bolt.Pull`, in the daemon's process.
  The handler opens no `HostGit` for these two operations.
- **Host side, records pull** (`runHostRecordsPull` in `internal/fabricengine/hostrecords.go`). It works like `git pull --ff-only`:
  1. fetch the records store under its remote-refs lock;
  2. read the branch's configured upstream;
  3. refuse with nothing moved when there is no upstream or the branch is not an ancestor of its upstream;
  4. move the branch by compare-and-swap;
  5. move the index and worktree with a confined `read-tree -m -u`, which keeps uncommitted changes.

  When the worktree move fails, it moves the branch back.
- **Tent side** (`internal/fabricengine/tentrecords.go`, `bolt.go`, `recordsgit.go`).
  `InstallTentRecordsCommitter` becomes `InstallTentHost`, which takes a `TentHost` of four routes:
  records commit, records pull, board commit and board pull.
  Inside a tent, these go to the host:
  - for the hub's own Bolt checkout: `Bolt.Commit`, `Bolt.CommitWritten`, `Bolt.CommitPathsHeld`, `Bolt.Pull` and `Bolt.PullThenCommitWritten`;
  - for the pair's own records worktree: `Fabric.PullWeft`.

  Every other process and checkout works in process, as before.
  `creelcli.TentHost` builds the routes from broker requests, and `cmd/lym/main.go` installs them.
- `PATTERN-tent-git-writes` gains the sections "The board writes and the records pulls" and "The locks across the broker".
  `PATTERN-strand-broker`, its `PATTERN.md` entry, `docs/overview.md` and the package docs name the new operations.

## Design decisions

- **Board operations run in the daemon's process, not under the host git policy.**
  The Bolt checkout is the records store's main checkout, and `openHostGitAt` refuses a main checkout,
  since the policy's admin-dir grant would then cover the whole common dir.
  Host-side lym verbs, the dobby's pull and the pusher among them, already run Bolt's git unconfined over the same tent-writable worktree.
  The tent cannot write Bolt's git config or hooks.
- **Records pull runs confined.**
  The records worktree is a linked worktree, so the move of its index and worktree runs under the host git policy, as a records commit's does.
  Only the fetch and the ref move run as host plumbing.
- **Locking.** The host takes no lock the asking verb may hold across its request, and a verb asks for a lock-taking operation holding none of that lock:
  - a board commit takes no board write lock, because `CommitWritten`, `PullThenCommitWritten` and `CommitPathsHeld`'s callers hold it;
  - a records pull takes only the store's remote-refs lock, for its fetch, and in-process callers of `PullWeft` cannot hold that lock either;
  - a board pull takes the push lock and board write lock itself, and `Bolt.Pull` takes neither before it asks.

  Inside a tent, `PullThenCommitWritten` asks for the pull first and only then takes the board write lock for its writes.
  So inside a tent a write can follow a commit another writer landed after the pull.
  In process the lock is held from the replay through every write.
- **What a routed pull reports.** A board pull's replay losses and moved refs are logged on the host, not recorded in the caller's `Mutations`.
  The caller gets the skip and its detail.
- **`Bolt.Commit` inside a tent** sends every uncommitted file as a board commit.
  It seeds no excludes, because the tent cannot write the store's `info/exclude`.
- **Left out.**
  - The records side of `Fabric.Pull`, the pair pull rule with its anchor, dirty and conflict stops.
    That flow also fetches the code store, which a tent cannot write anyway.
  - `Bolt.Push` and records pushes.
  - Commits a tented verb makes in another pair's records worktree.
  - Dropping the `bolt-git-*` grants and their probes in the tent check.

## Tests

- `TestDecide` (`internal/strandbroker/decide_test.go`) adds these rows:
  - records pull: served on the own records branch; refused off it; refused with a message;
  - board commit: served; refused when it reaches an embedded repository; refused during a merge; refused with no pathspec; refused with allow-empty;
  - board pull: served; refused with no Bolt branch; refused with pathspecs.
- `TestClient_SpeaksTheBrokerVerbs` checks that `skip` and `skipDetail` travel.
- `TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts` (real tenter and host git policy) adds these subtests:
  - a records pull fast-forwards the records branch to a pushed upstream and keeps an untracked file;
  - a board commit's facts name the Bolt branch, and the commit takes its path alone and leaves another untracked file;
  - the tented-routes subtest now installs a `TentHost` whose routes record what they are sent.
    It checks that `PullWeft`, `CommitPathsHeld` and `Bolt.Pull` of the own pair and hub reach their routes.
    It also checks that another pair's records commit stays in process.

No test was run while this description was written.

## To check by hand

- The tmux-tier smoke `TestSmokeTentedGitReachesTheHostThroughTheShim` does not cover the new operations.
  No test drives a board commit or pull through a real daemon.
- The records pull subtest assumes the broad hub's records branch tracks `origin`, which `addBroadPair`'s push sets up.
  It fails fast with a named precondition if not.

## Merge danger

**Door:** two-way
**Blast radius:** board

A tented session running this lym against a creel daemon started by an older lym gets every board commit and pull refused as an unknown git operation.
Its board writes then fail until the daemon is restarted on the new binary.
A revert restores the in-process writes, since the grants are unchanged.

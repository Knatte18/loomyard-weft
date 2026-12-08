# gitrepo: share one go-git object store per common git directory

The prime's dobby used about 15 % of a core on average while mostly waiting.
With this change a process decodes a repository's pack indexes once per pack set, not once per handle.
`TestLinkedWorktree_Parity` pins this: a read through a fresh handle builds no index again.
The effect on the dobby's CPU is not measured.

## What was seen

A 10 s `top` sample on Neve, with three to four runs in flight, showed the prime's `lym beam dobby` at 44 % of one core.
It had used 11 h 25 min of CPU in 73 h since it started.

The cause is inferred, not profiled: no CPU profile or stack sample was taken.
Sampling the process's CPU and I/O counters showed bursts of reads about the size of the records repository's pack indexes.
That fits how the code read objects before this change:
every `gitrepo.Repo` opened its own go-git storage, and its first object read decoded every pack index of the repository.
The prime's records checkout, every task's records checkout and the board checkout are all worktrees of one records repository.
Each fresh `Repo` on any of them paid the full decode.
A tick opens several: the run listing's handles, the park-mark read at the head of each task's records checkout, and the pushers' ahead checks.

The wakes themselves are already event-driven: the loop wakes on a file event, a pass exit or its probe timer, and on a quiet hub its timer backs off to a minute.

## The change

- Every handle on a checkout of one common git directory now reads objects through one go-git object store the process keeps, in `internal/gitrepo/gogit.go`.
  A long-lived process decodes a repository's pack indexes once per pack set, not once per handle.
- `readGoGit` holds the store's lock across each read, since go-git builds and drops its index without synchronization.
  Before the read it compares the pack set on disk, by the name and size of each `.idx` file, with the one the index was built from.
  It rebuilds the index when they differ: a fetch adds packs, and a repack or garbage collection deletes packs a kept index points at.
- The not-found retry stays, for a pack written while a read ran.
- A failed index build is dropped rather than kept.
  Over one, only a read that succeeds without looking up an object, such as of a ref, is returned.
  Every other read reports the build's error, so a missing index never reads as a missing object.
- Each checkout's own go-git storage still reads its refs, config and index, so per-worktree state such as `HEAD` is unchanged.

The `PATTERN-gitrepo-client-boundary` background's go-git read-helper section and the `gitrepo` package doc describe the shared store.

## Tests

- `TestGoGit_StandaloneRepo` gains a step for the hazard a kept index brings.
  A handle builds the index over a pack, `git repack -a -d` deletes that pack, and a fresh handle then reads an object from it.
- `TestLinkedWorktree_Parity` gains a step pinning that handles on two worktrees of one repository read through one store,
  and that a read through a fresh handle rebuilds no index while the pack set is unchanged.
- The two reindex-count steps read the count from the shared store, and the absent-object step now allows no reindex.
- `TestGoGit_StandaloneRepo` gains a step that packs a commit while a read runs, so only the retry resolves it.
  A further step breaks a pack index: the tag listing fails, a `HEAD` read succeeds, and reads recover once it is restored.

## Design decisions

- The fix is in `gitrepo` rather than in the dobby's wiring.
  Callers that each open a fresh `Repo` over the records repository are spread over fabric, the run reader, the pushers and the landing reads.
  One store per common directory covers all of them, and it holds one copy of the index where per-path handles would hold one per worktree.
- The dobby's loop is not made event-driven, and no CPU profile is taken.
  The read bursts point at the cost of each tick rather than the number of ticks,
  and the probe tick reads things no file event announces, such as agent activity and process liveness.
  An event-driven probe tick becomes its own change only if the dobby still costs much CPU while waiting after this one is installed.
- Reads over one repository are serialized in a process.
  go-git builds and drops its pack index without synchronization, so the shared read lock becomes an exclusive one.
  No benchmark compares the throughput of the two.
- A store lives as long as the process, with go-git's default object cache.
  For each repository a process reads, it keeps the decoded indexes and an object cache of up to 96 MiB until it exits.
  The dobby reads few repositories.
- No after figures were taken: the dobby that runs the hub runs the installed binary.
  Measuring its CPU after installing this change is left as follow-up work.

## To check by hand

- `probeDue` in `internal/dobbyengine/loop.go` is still set on time alone.
  After installing, measure the prime dobby's CPU while it waits, to decide whether the event-driven tick is still needed.
- The step "a broken pack index fails object reads and is not kept" in `internal/gitrepo/gogit_test.go` pins less than its name says.
  It overwrites the `.idx` with six bytes, which changes the file's size, so the fingerprint changes on restore and even code that kept a failed build would pass.
  Its first check accepts any error, including a not-found where the index error is wanted.
  A corruption of the same length, with an assertion that the error is not `plumbing.ErrObjectNotFound`, would pin both.
- The `forcePackIndexFreeze` comment in `internal/gitrepo/parity_test.go` says a later read resolves the packed object "only because" `readGoGit` rebuilds before the read.
  The not-found retry resolves the same shape, so the `RepackBetweenCommitAndRead` rows pass without the pre-read rebuild;
  only the deleted-pack step of `TestGoGit_StandaloneRepo` pins that rebuild.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo

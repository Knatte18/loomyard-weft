# gitrepo: share one go-git object store per common git directory

The prime's dobby used about 15 % of a core on average while mostly waiting.
This change removes the cause measured in a live dobby, which was not how often it wakes.
The cost was in what each wake did.

## What was measured

The live prime dobby on Neve, with three runs in flight, was sampled from `/proc/<pid>/stat` and `/proc/<pid>/io` every half second for 90 seconds, on the binary before this change:

- Every ~30 s probe tick kept one core busy for about 12 s, then the process sat idle until the next tick.
- The busy phase was a row of bursts, each reading ~27 MB at ~1.5 s of CPU.
  27 MB matches the pack indexes of the records repository: 868k objects in 16 packs, 24 MB of `.idx` files.
- Over its life the process had used 11 h 25 min of CPU in 73 h and read 711 GB in 5.4 billion read calls.

The cause: every `gitrepo.Repo` opened its own go-git storage, and its first object read decoded every pack index of the repository.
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
- Each checkout's own go-git storage still reads its refs, config and index, so per-worktree state such as `HEAD` is unchanged.

The `PATTERN-gitrepo-client-boundary` background's go-git read-helper section and the `gitrepo` package doc describe the shared store.

## Tests

- `TestGoGit_StandaloneRepo` gains a step for the hazard a kept index brings.
  A handle builds the index over a pack, `git repack -a -d` deletes that pack, and a fresh handle then reads an object from it.
- `TestLinkedWorktree_Parity` gains a step pinning that handles on two worktrees of one repository read through one store,
  and that a read through a fresh handle rebuilds no index while the pack set is unchanged.
- The two reindex-count steps read the count from the shared store.

## Design decisions

- The fix is in `gitrepo` rather than in the dobby's wiring.
  Callers that each open a fresh `Repo` over the records repository are spread over fabric, the run reader, the pushers and the landing reads.
  One store per common directory covers all of them, and it holds one copy of the index where per-path handles would hold one per worktree.
- The tick's steps were not restructured into per-event work.
  The measurement showed the cost per tick, not the number of ticks, and the probe tick reads things no file event announces, such as agent activity and process liveness.
- Reads over one repository are serialized in a process.
  go-git's object storage is not safe for concurrent use, and its reads are CPU-bound, so concurrent reads gained little.
- A store lives as long as the process, with go-git's default object cache.
  The dobby reads few repositories, so its memory grows by about one decoded index per repository it reads.
- No after figures were taken: the dobby that runs the hub runs the installed binary.
  The after measurement is filed as note `dobby-cpu-after-shared-store`, which waits on this change.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo

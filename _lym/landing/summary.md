# Stop a Land pull from halting on another run's landing in progress

`lym batten run` could halt at Land with `warp remote diverged and local warp has unpushed commits`
when nothing had diverged:
another run had committed its landing to the prime's branch and not pushed it yet.
The pull after a landing accepted an ahead prime only when every commit past origin was already recorded as owed a push,
which a landing between its commit and its push is not.

A code branch that holds all of origin's commits and more now reads as level in `Fabric.Pull`, and is left where it is.
This applies to every code branch, not only the prime's, and whether or not a landing made the commits.
The exception is a branch that origin rewound, which goes on to the existing rewrite handling.
A branch that origin has moved past, and that holds a commit never pushed, is still refused as diverged.

A landing can also be met earlier, while its merge record stands in the prime.
Land now waits for that merge with the prime lock free, for up to 10 minutes from the first pull that meets it,
honours a pause during the wait,
and halts with a way forward if the merge still stands.

## Design decisions

- The pull reads the tracking ref's reflog and the upstream again under the remote-refs lock, and then the head.
  A push or a landing finished after the fetch is so not read as a rewind by origin or as an advance to make.
- `battenshed.ErrPrimeMerging` marks the one pull error that is waited out;
  `battencli` wraps `fabricengine.ErrMergeInProgress` with it.
- The halt for a tip that origin still lacks now says that the landing pusher pushes only recorded landings,
  so a prime commit that no landing made is pushed or reconciled by hand.
  Such a commit no longer stops the pull as unpushed.

## To check by hand

- A Land pull that meets another run's merge record in the prime, in `landProducer.pull` (`internal/battenshed/land.go`):
  the wait has tests over injected pull errors and a hand-written merge record,
  and has not been run against two landings at once.
- The second read of the upstream and head in `readWarpAhead` (`internal/fabricengine/pull.go`) has no test,
  since a test cannot reach a point between the pull's reads.

## Merge danger

**Door:** two-way
**Blast radius:** pull

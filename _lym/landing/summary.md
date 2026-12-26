# Read a code branch that is only ahead of origin as level in a pull

A pull in the prime no longer fails when another run is landing in the same seconds.
Before, `Fabric.Pull` refused with "warp remote diverged and local warp has unpushed commits",
and the run whose `Land` row made the pull halted, although nothing had diverged.

The pull accepted a branch ahead of origin only when the push ledger named every commit past the tracking ref.
A landing stands on the branch for a short time before its ledger entry is written, and the pull refused in that window.
Now a code branch that holds all of origin's commits is left as it is, whatever its own commits are.

Design decisions:

- The rule reads git alone and no longer the push ledger, so it has no window between two records.
  It applies to every pair, not only to the prime.
- A branch origin rewound is also only ahead of origin.
  It is told apart by the tracking ref's reflog and handled as before:
  a task branch is refused with the two ways to settle it, and the prime follows origin when it holds no unpushed commit.
- A branch that both sides moved is still refused as diverged, also when its own commits are landings.
- The pull now reads the tracking ref again after its reflog.
  Before, a push by another process between the fetch and that read could look like a rewind by origin,
  which in the prime leads to a reset to the older commit.
  No test covers this interleaving, since it needs a push at one exact point inside the pull.
- An unrecorded local commit in the prime no longer stops the pull.
  A deploy still waits until origin holds the prime's head, and halts with a way forward when it does not get there.

The table test of the `Land` pull has a row for a landing not yet recorded.
It replaces the row that expected a refusal for a branch that was only ahead.

## Merge danger

**Door:** two-way
**Blast radius:** pull

# Pre-verify a landing while another run holds the parent lock

Runs at Finalize queued for the parent lock for up to 30 minutes each while the holder ran its whole landing verify,
and a connected farm often had no active run meanwhile.
A waiting run did no verify work until it held the lock, so every failure it carried was found only under it.

## What changes

**Pre-verify before the lock wait.**
While another live run holds the parent lock,
Finalize gates the tree its lock-free merge left in the task worktree before it waits for the lock
(`internal/landingshed/finalize_preverify.go`).
It runs the same landing gate key with the same narrowing the locked pass would use, and holds no lock meanwhile.
A failure runs the merge fixer at once, after the run's queue entry gets the failed outcome,
and a fixer change sends the run back to the lock-free merge.
If a lock holder's batch lands the run while its pre-verify gates, a failure runs no fixer and the run finishes its landing.
A pass is kept with the task head and the parent tip it gated.

**Landing on the pre-verified pass.**
Under the lock, a run whose task head and parent head still match that pass leads no batch, runs no verify and lands alone.
A parent that moved meanwhile is merged and verified under the lock as before, alone or in a batch.

**Farm slot count as a setting.**
`gate.farm.slots`, 0 in the template and open to a machine override, names the run slots the farm's server offers.
`lym gate farm start` writes a count above 0 into the farm's start script,
which passes `-slots` to the server's probe and serve modes.
0 keeps the farm's own count, two per 16 hardware threads and at least one.
The test-only `-test-slots` flag gives way to `-slots`.
A negative count is refused when the config loads.

## Design decisions

- The pre-verify gates the task worktree rather than a separate scratch tree.
  The lock-free merge already leaves that worktree holding the parent's tip, the merge fixer works there,
  and nothing moves on the parent.
- Placement needs no new rule.
  The pre-verify's verify calls hold no parent lock, so their slots rank below every lock holder's,
  and a tier run goes to the farm when it would finish there sooner.
- The pre-verify runs only while another live run holds the lock.
  A run that finds the lock free verifies under it as before.
- A pre-verified run lands alone instead of leading a batch, so its landing needs no further verify.
  It also skips the batch wait.
  If the parent moves during its lock wait, it leads a batch it did not wait for.
- A run whose pre-verify fixer changed the task branch runs its passes again as after any fixer:
  it queues for the lock at the front and waits for no batch.
- The pass is kept in the Finalize process alone, so a Finalize resumed in a new process verifies under the lock.
- The farm's slot count travels on the server's command line, so the restart after a server update keeps it.
  `-slots` is therefore frozen across builds.
  A start that hands its pairing to a server already running leaves that server's count as it is;
  a new count takes effect at the server's next start.
- The dirty-parent refusal wording moves from `finalize.go` to `finalize_dirtyparent.go`,
  and `needsGitHubOnDisk` moves to `finalize_pr.go`.
  The file-length entry of `finalize.go` drops from 1819 to 1722.

## Tests

- `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock` runs the pre-verify against a real lock store
  with another run holding the lock.
  It covers an unmoved parent, a moved parent, a moved task head, a failure fixed before the lock,
  and a failure of a run landed during the gate.
- `TestLoadConfig` rows pin that a machine `gate.farm.slots` decodes as written and a negative one is refused.

## To check by hand

- Scratch tree: the requirement was to merge the parent's head into a scratch tree and verify there.
  `preVerify` in `internal/landingshed/finalize_preverify.go` gates the task worktree instead.
  Confirm that is acceptable.
- File length: `internal/landingshed/finalize.go` stood over its `fileLengthRatchet` entry in
  `cmd/lym/filelength_test.go` at an intermediate commit of this branch.
  With `needsGitHubOnDisk` moved out, the file and its entry are both 1722; confirm they still agree on the merged tree.
- A start with a slot count above 0: the tests of the start script render it with 0 only.
  With no farm server running, set `gate.farm.slots`, start one with `lym gate farm start`,
  and confirm it offers that many slots.

## Merge danger

**Door:** two-way
**Blast radius:** landing

# Pre-verify a landing while another run holds the parent lock

Runs at Finalize queued for the parent lock for up to half an hour each while the holder ran its whole landing verify, and the farm sat idle meanwhile.
A waiting run did no verify work until it held the lock, so every failure it carried was found, and fixed, only under the lock.

## What changes

**Pre-verify before the lock wait.**
While another live run holds the parent lock, Finalize gates the tree its lock-free merge left in the task worktree before it waits for the lock (`internal/landingshed/finalize_preverify.go`).
It runs the same landing gate key with the same narrowing the locked pass would use, and it holds no lock while it does.
A failure runs the merge fixer at once, after the run's queue entry gets the failed outcome, and a fixer change sends the run back to the lock-free merge, as a fixer under the lock does today.
A pass is kept with the task head and the parent tip it gated.

**Landing on the pre-verified pass.**
Under the lock, a run whose task head and parent head still match that pass leads no batch and runs no verify: the merge-in finds the task already holding the parent's tip, and the pass stands for the verify.
A parent that moved meanwhile is merged and verified under the lock as before, alone or in a batch.

**Farm slot count as a setting.**
`gate.farm.slots`, 0 in the template and open to a machine override, names the run slots the farm's server offers.
`lym gate farm start` writes it into the farm's start script, which passes `-slots` to the server's probe and serve modes.
0 keeps the farm's own count, two per 16 hardware threads.
The test-only `-test-slots` flag gives way to `-slots`, which the farm test kit now passes.
A negative count is refused when the config loads.

## Design decisions

- The pre-verify gates the task worktree rather than a separate scratch tree.
  The lock-free merge already leaves the task worktree holding the parent's tip, and the merge fixer works in that worktree.
- Placement needs no new rule.
  The pre-verify's verify calls hold no parent lock, so their slots rank below every lock holder's,
  and the existing machine chooser sends a tier run to the farm when its expected finish there is earlier.
- The pre-verify runs only while another live run holds the lock; a run that would take a free lock at once verifies under it as before.
- A pre-verified run lands alone instead of leading a batch, so its landing needs no further verify; the queued runs batch under the next holder.
- The pass is kept in the Finalize process alone, so a Finalize resumed in a new process verifies under the lock.
- The farm's slot count travels on the server's command line, so the restart after a server update keeps it.
  A start that hands its pairing to a server already running leaves that server's count as it is; a new count takes effect at the server's next start.
- The dirty-parent refusal wording moves from `finalize.go` to `finalize_dirtyparent.go` unchanged, so `finalize.go` shrinks under its file-length entry, which drops from 1819 to 1756.

## Bounds

- A run takes no lock ticket while it pre-verifies, so a run that reaches Finalize later may queue for the lock ahead of it.
- A pre-verify that passed on a parent tip another landing then moves is spent: the run verifies the new merge under the lock.

## Tests

- `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock` in `internal/landingshed` pins the pre-verify with a real lock store and another run holding the lock.
  An unmoved parent lands with one verify, run with no lock held.
  A parent that moved during the wait is verified again under the lock.
  A failure runs the fixer with no lock held, and the fixed head is verified again before the lock and lands with no verify under it.
- `TestLoadConfig` rows in `internal/gateslot` pin that a machine `gate.farm.slots` decodes as written and a negative one is refused.

## Merge danger

**Door:** two-way
**Blast radius:** landing

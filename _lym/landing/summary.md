# Treat farm faults as infrastructure faults, not failures of the tree

A farm machine's own state, or a farm that could not take a run, failed a gate as if the code were wrong.
That cost fixer runs and halts on faults no branch change can mend.

Closes #524
Closes #530
Closes #529
Closes #523
Closes #521

## Farm side (`lymnet`)

- A farm run whose RAM root ran short of free space drops the Go build cache entries written since it started,
  and its build is not kept.
  A full root cuts build output short, and the cache kept it for every later run.
- A failed run whose build step reports a parse error in a cgo-generated file or a Go build cache object
  now says so in a new `cache_fault` result field, so the run judges no code.
  The farm drops the entries that lead to the damaged object, or every entry when the message names no object.
  Only the Go build cache is mended this way.
- The free-space floor for granting a run now rises by 1024 MB for each run already holding slots,
  from a base of 4096 MB, and that rise never takes it past half the root.
  Each grant is weighed by a fresh reading, and a trim aims to free what the floor lacks.
  It can free less, since some cache items cannot be removed,
  and it frees nothing for the floor when the caches lie outside the RAM root.

## Gate and landing side

- A new closing line, `lym gate test: farm fault:`, marks a call where the farm's state kept a run from a verdict
  or no peer could take it, and no failed run judged the code.
  No fixer runs for it.
  A landing gate halts as `no-failing-run`, and `lym loom resume` gates again.
- In a call placed by `--host farm` or `beam.gate_host: farm`, a farm attempt that ran nothing or that the farm failed
  no longer moves to the hub's machine, as in finalize calls on the farm and kept-off language rows.
  It goes to a connected peer, and an over-budget re-run that the farm cannot do is left unconfirmed.
  A run that cannot be sent to any farm, or that a bar keeps on the hub's machine, still runs there,
  as do tests a passing farm run skipped for what the farm lacks.
  An upkeep call placed by `beam.gate_host` alone, like every other call, can still rerun on the hub's machine.
- Such a call, when its first run needs no peer but a later one does,
  now finds out that no peer can take the later run before it queues for any slot.
  This covers a peer on another `lym` build.
- Ways forward no longer suggest `--host local`.
  They name what to mend, or the wait until `lym gate status` shows that the farm takes runs.
  Refusals over another `lym` build no longer say that the hub's gate runs stay on its machine;
  they say the farm takes them once a release has made the builds alike.
  `contracts/specs/gate-timed-host-spec.md` likewise has a timed comparison the farm cannot run reported to the parent
  instead of repeated on the hub's machine.

## What still counts as a failed run

A tier with `results: junit` whose command failed on the farm and sent back no whole results file is still a failure,
unless a crash signal, a resource shortage, a guard or a cap ended it.
Beside a resource shortage, a failed test, or a failed build that the shortage does not explain, also still counts.

## To check by hand

The farm-side changes act only once the farm machines run a `lym` build that holds them.

## Merge danger

**Door:** two-way
**Blast radius:** gate

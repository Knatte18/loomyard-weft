# Run the finalize gate on this machine when the farm is gone

A `lym gate test --gate finalize` call with no `--host` was pinned to the farm under every `beam.gate_host` but `local`.
A farm that was down therefore held the lock on the parent branch, and nothing could land until it came back.

## What changes

- Under `beam.gate_host` `auto` or `farm-first`, such a call now places its tier runs farm-first:
  a peer with free slots takes the run, and otherwise the machines are weighed.
- It waits for a peer expected back at most `farmcore.FarmFirstWait`, two minutes, over all its tier runs together.
  Then the runs go to this machine's slots.
- A run the farm fails or loses midway is rerun on a connected peer within that same bound, or else here.
  When the rerun on a peer is a farm fault too, the run goes here once more.
- A run whose lease ran nothing tries the next connected peer, and then runs here.
- A package budget re-run that the farm cannot do now runs here for these calls, instead of being left unconfirmed.
- The line saying that a farm-first run stays here now says that the farm is gone or takes no run,
  how long the wait for a peer was, and why no peer took it.
  This holds for every farm-first call.

Under `beam.gate_host: farm` and `--host farm`, a call still waits on peers alone and never falls back.
Nor does a run of a language this machine is kept off.

## Design decisions

- A farm fault is still no verdict on the code, and blames no run of a landing batch.
  The landing code is unchanged: its held lock and its own retry now meet only the faults this fallback leaves,
  such as those under `beam.gate_host: farm`.
- Only the finalize call shares one wait over its runs.
  Any other farm-first call keeps its bound per run.
- During a deploy, a finalize call no longer waits up to 30 minutes for a peer to take the new release.
  It runs here after the two minutes.
- When a peer is up but has no free slot, the finalize call can choose this machine, as any farm-first call does.

## To check

- The tests cover the fallback with scripted farms.
  Turning off a real farm during a landing was not tried.
- The changed and new test rows have been compiled and vetted, and not run by the author.

## Merge danger

**Door:** two-way
**Blast radius:** landing

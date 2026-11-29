# Dobby posts a refused beam.autonomy when it lists the run

A dobby told its orch of a run's refused `beam.autonomy` value only while it built one of its own stamped mails about that run: a gate-hold notice, a run notice or a watch line.
The halt notices loom and batten post themselves stamp through `hubgeom.Autonomy`, which drops the refusal.
So under `beam.run_watch` off, a run whose halts come only from loom or batten was stamped `false` and its mistyped level was never reported.

## What changes

- `hubDobbyDepsStarting`'s `Runs` seam reads each listed run's level through `runAutonomyStamps` after `battencli.DobbyRuns` returns.
  The dobby's scheduling step calls that seam on every tick, so each listed run's value is checked whether or not a mail about it goes out.
- `runAutonomyStamps` gains `level`, the read-and-tell half of `stamp`, which `stamp` now calls.
  The refusal still posts once per episode, and a successful read still ends the episode, so a tick-by-tick read adds no repeat mails.
- The `beamcli` package doc states the listing read.

## Design decisions

- The check sits in the beamcli wiring of the `Runs` seam rather than a new `dobbyengine` seam.
  The episode state and the post already live in `runAutonomyStamps` there, and every tick already lists the runs, so the engine needs no new step.
- Every listed run is read, a done one included, as each listed run is the scope asked for.
  A done run is cleared soon after, and its episode then posts nothing more.

## Tests

- `TestHubDobbyDeps_RunListingPostsARefusedAutonomy` lists one run whose `beam.yaml` holds `autonomy: maybe` over a real hub and in-process creel daemon, and asserts the prime's dobby posts the refusal with no other mail.
  It fails before the fix, since the listing posted nothing.
- The existing stamp test now shares its hub setup, value writer and creel log read with the new test through file-level helpers, and asserts the same mails.

## Merge danger

**Door:** two-way
**Blast radius:** dobby

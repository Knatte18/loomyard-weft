# tender: judge a resume's adopt hold under the pause record lock

`tenderengine.Resume` read the board's adopt hold before taking the pause record's lock, then acted on that snapshot inside the locked lift.
An adopt that landed in between had its fresh `bolt-hold` entries lifted by a hub-wide resume, with no replacements written.
The held sessions then got resume lines and their pair pushes spawned while the adopt hold stood.

The lift now reads the hold inside the pause record's update.
A hub-wide resume keeps those `bolt-hold` entries, and a slug resume of such an entry is refused.

## Design decisions

- **The pull is split from the read.**
  A new `Deps.PullBolt` seam pulls the Bolt before the resume takes the lock, so no network operation runs under it.
  `Deps.BoltHold` now only reads the local Bolt and must not pull, because it is called with the lock held.
- **A slug resume judges the hold twice.**
  The first check, before `Clear`, keeps a refused slug from having its pause intent cleared.
  The second, under the lock, catches a hold or `bolt-hold` entry that appeared meanwhile.
  `readResumeHold` serves both.
- **A late refusal can leave the pause intent cleared.**
  When only the second check refuses, `Clear` has already run: the entry stays live, but the run's pause intent is gone.
  The `Resume` doc comment says so.

## To check

- The new `TestResume` cases simulate the adopt landing through the `Clear` hook, against fake seams.
  The change adds no test for the `tendercli` side, where `pullBolt` now pulls and `boltHoldState` only reads.

## Merge danger

**Door:** two-way
**Blast radius:** tender

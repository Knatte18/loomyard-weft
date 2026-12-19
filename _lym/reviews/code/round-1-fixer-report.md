---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer report, code round 1

## Changes

Both findings change `_lym/landing/summary.md` alone, so there is no code commit and no gate run.
No test was added or changed.
`lym loom validate-description` passes on the edited summary.

- F1: `## Why four minutes` now splits the re-execs at the start of the hold.
  The 75 from before it are marked as binding no hold, and the choice, table and median rest on the 23 under it.
  The measurement bullet under `## Design decisions` said three days of re-exec lines bound holds, so it is rewritten to match.
  The 62-minute exclusion moved into the paragraph on the 75.
  I recomputed the split from the prime dobby's log and main's first-parent landings and got the review's figures.
- F2: the summary now says a hold is the landing-to-re-exec time less the deploy and up to two probe intervals, and gives hold lengths as such.
  Both "a minute sooner" claims now say up to a minute, for a hold standing past four minutes.
  The five-minute bound's effect is stated conditionally.
  It reads "about 15 seconds" off the five long holds that ended within 5 minutes 39 seconds,
  since the old "about 20 seconds" figure was computed on the pooled set.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

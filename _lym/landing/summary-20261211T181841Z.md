# Decline the second-round verify fix the run-time study ranked third

The run-time savings study ranked a third proposal: after an arbiter continues a round whose fixer reported a BLOCKING finding fixed,
run the Bouncer's verify pass instead of a whole second Code-Review round.
Before that change, the study asked for a read of the second rounds that raised a BLOCKING finding.
That read shows the saving does not exist, so this change edits no code and records the study's rank 3 as declined.

## What the read found

The source is the archived runs of 2026-12-05 to 2026-12-11: their Code-Review escalation, decision, verification, review and fixer-report files.

- The Bouncer already verifies, before any budget escalation, the BLOCKING findings a fixer reports fixed (`closeVerifiedBlocking` in `internal/shedadapters/bouncerverify.go`).
  An arbiter sees only the entries that pass leaves open.
- 64 of the 67 round-1 continues answered an escalation with cause `decision`:
  the second round carries out the answer to a decision-class finding, which takes a fixer, not a verify pass.
  Only 3 were budget continues over open BLOCKING entries.
- Of the 31 runs whose second round raised a BLOCKING finding,
  14 held a round-1 finding still open, mostly one the parent held or a ruling not yet carried out;
  8 held a defect the round-1 fix introduced, 8 a defect round 1 missed, and 1 a MEDIUM finding fixed in part.
  A verify of the round-1 fix would see none of the 16 new or missed defects.

## Changes

- `docs/research/run-time-savings-study.md`: the preamble's outcome records rank 3 as declined, with the figures above.
  The status stays `open`, since ranks 1, 2, 4 and 5 are not yet settled.
- `docs/research/README.md`: the study's index entry carries the same outcome.

## Design decisions

- The figures go into the preamble's outcome and the index entry, not into the rank 3 section,
  since a change that declines a study leaves the report body as it was (`PATTERN-research-preamble`).
- A concurrent change that acts on rank 2 rewrites the same preamble and index lines;
  whichever lands second merges both outcomes into one.

## Merge danger

**Door:** two-way
**Blast radius:** docs

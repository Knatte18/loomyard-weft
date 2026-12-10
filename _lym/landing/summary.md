# Split loomcli's parent push flow and move its rules to tier0

`internal/loomcli`'s parent push test was one serial chain of scenarios over a single hub.
It is now four parallel flows, each over its own copy of the four-pair runs template.
Rules that production code decided inline between its reads are now pure functions with tier0 rows.
No behaviour change is intended.

A traced tier1 call of the package starts 15,587 git processes, down from 16,063.
The earlier figure was measured at `314b09edf`, whose Go code this change's base shares.
In one tier1 call of 10.6 s, at a load of 8.5 on 12 cores,
the four flows read 2.4 to 4.6 s and the local landing flow, which is unchanged, 5.2 s.
This carries out rank 3 and part of rank 5 of
`docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md`.
The study's preamble and its `docs/research/README.md` entry record it.

## What moved

- `internal/runpusher`:
  `DecideParentPushRead` decides whether a landing tip is still owed and which refusal read answers.
  `StandingFailedPush` selects the failed-push record that stands for a parent.
  `internal/loomcli/landingparentpush.go` calls both.
  Inside the parent step, `holdWholeParentPush` and `landingAccounted` are extracted the same way.
- `internal/loomcore`:
  the risk budget's refusals and hard-cap way forward, whether a red-first lift passes a closed scope,
  darn's tree-scope classification, and how a review's document subject hashes each path.
  The `loomcli` code each came from calls it.
- `internal/planparser` exports `IsTopLevelPlanFile`.
  The plan subject hash uses it in place of `loomcli`'s own copy of the same file name pattern.

## Real-git coverage that goes

These parent push scenarios are removed:

- a prime owned by another machine, refused until adopted;
- a dropped landing under a newer one, refused until rebased, including that removing its pair does not record it again;
- a beam parent's dropped landing, held back until rebased.

Tier0 tests in `internal/runpusher` hold only part of what they checked:
a parent owned elsewhere is refused with its adopt command and nothing is pushed,
a blocker caps the pushed tip, a removed landing commit is not pushed,
and a dropped run is not recorded again.
No test now covers the dropped landing's refusal, its rebase way forward or its release once the parent is rebased.
Check that path by hand, or accept the gap.
Nothing proves the wiring of the removed scenarios' decisions over real git.
The beam flow still pushes a member's landing through the beam's own target.
A landing whose done write failed is still checked not to be pushed behind an origin that moved ahead.

Some hub assertions in the risk budget, entry label and tree scope integration tests are removed too,
mostly where a tier0 row now holds the rule.

## Merge danger

**Door:** two-way
**Blast radius:** loom

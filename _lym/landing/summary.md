# Bench the Discussion, Plan and Code-Review fans on Sonnet against Opus

Adds the study `docs/research/sonnet-fan-bench.md`, its data folder `docs/research/sonnet-fan-bench/`,
and its entry in the research index.

The study asks whether the review lens fans of Discussion-Review, Plan-Review and Code-Review
can run on `claude-sonnet-5-5` instead of Opus and still find what Opus finds.
Six first rounds were replayed on Sonnet at medium effort with each perch's full round-1 fan,
and judged blind against the recorded `opus[medium]` round on the same input.

## Findings

- Sonnet raised about half of the valid high- or medium-impact defects the Opus rounds raised:
  2 of 4 on Code-Review, 12 of 23 on Discussion-Review and 7 of 13 on Plan-Review.
  It raised 4 that Opus did not, and none of its findings was judged false.
- On both Code-Review inputs Sonnet missed the defect `arras-code-perch-yield` rates high:
  the endless wait of a session that never fits a fresh window, and a secret added then deleted in one batch.
- Sonnet cost 37% to 53% of the Opus round where both are priced, and took 56% to 87% of the time.
- One Sonnet Discussion round failed the fork audit after writing its review,
  since a fork pushed between two scratch repositories it had made.

The report recommends Opus for all three perches and no further bench.

## Design decisions

- The inputs follow a decision recorded after the question was set:
  every arras and tapestry run with all three perches ran its Code-Review round on Sonnet,
  so the Code-Review inputs are two darn runs with an Opus round 1 (`spawn-fits-window`, `sensitive-path-commit-guard`),
  and the Discussion and Plan inputs are `push-retry-not-halt` and `raddle-recipe`.
  The cap of six Sonnet rounds and no Opus rerun stands.
- Each Sonnet round ran the real review row once, in a bench pair holding the run's records at the round's start,
  and stopped before the fixer.
  The Code-Review rounds' code, lost to squashed landings, was rebuilt from the diff the Opus reviewer read,
  and every post-image blob was checked against the diff's index lines.
- The halted round's review, written before the audit failed it, is the one judged; no seventh round was run.
- The judges were Sonnet subagents, blind to which review came from which model; the report names this as a limit.

## Merge danger

**Door:** two-way
**Blast radius:** docs

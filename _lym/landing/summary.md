# Research: whole-tree test tier times on Neve and Septim

Adds `docs/research/bench-tier-times-neve-septim.md` and its index entry.
The study records how long the test tiers take over the whole tree, on Neve alone and on Septim's farm,
and asks whether that is lower than before the gate-speed work.

- Tier 0 and tier 1 were timed once on each host, on machines that were not quiet.
- Tier 2 has a figure for Neve only, taken from an earlier study's run; `lym gate report` shows none for Septim.
- Whether the tiers are lower than before is mostly unanswered, since the report lacks the figures needed.
  The one comparison it allows, tier 1 on Neve, reads higher: 217.9 s against 167.2 s on 2026-12-08.
  It is weak: one run on each side, unknown load for the earlier one, more tests,
  and a second `go` command for the `lymnet` module.

The study's status is open; nothing has acted on it yet.

To check by hand, both in `docs/research/bench-tier-times-neve-septim.md`:

- Neve's CPU cells, under `## Figures`:
  the tier 0 and tier 1 values are sums of `package_costs` from each call's run record, not figures the report shows.
- The tier 1 comparison on Neve, under `## Comparison with whole-tree calls before 2026-12-16`:
  confirm that it accounts for the separate `lymnet` module command, whose own time was not measured.

## Merge danger

**Door:** two-way
**Blast radius:** docs

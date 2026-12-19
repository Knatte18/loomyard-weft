# Report whole-tree tier 0 and 1 times on Neve and Septim

Adds `docs/research/bench-tier-times-neve-septim.md` and its index entry.
The study asks how long each tier takes over the whole tree on Neve and on Septim's farm,
and whether that is lower than before the gate-speed work.

| Tier | Neve wall s | Septim wall s |
|---|---|---|
| 0 | 84.9 | 96.8 |
| 1 | 217.9 | 160.9 |

The question stays mostly unanswered.
`lym gate report` totals `finalize` runs across tiers, keeps only the newest CPU time of each package
and holds no load, so it yields no tier 2 figure and no CPU time for Neve.
The one earlier whole-tree record it isolates is a tier 1 run on Neve on 2026-12-08, at 167.2 s against 217.9 s now,
one run on each side and with a tree that has since grown.

Design decisions:

- Each call passes `--all`, since a `--tier` call without it runs only the diff scope.
- The figures come from `lym gate report`, the calls' own output, `uptime` and `lym gate status`.
  What these do not hold is reported as not available.
- Septim's load average is not reported, as no `lym` verb gives it.

Not run: a tier 2 call, and any repeat on a quiet machine.

## Merge danger

**Door:** two-way
**Blast radius:** docs

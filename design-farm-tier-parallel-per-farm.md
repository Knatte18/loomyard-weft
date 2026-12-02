# Per-tier farm parallelism keyed to the farm machine

`farm-tier-parallel-per-farm` · Note · enhancement, farm, gate, config

## Seen (2026-12-02)

`farm-silence-and-parallel`'s Code-Bouncer round 1 found that `gate.farm.tier_parallel` is one hub-side map keyed by tier alone.
It applies to whichever farm the hub holds, with the override on the hub machine's layer;
the default per-tier counts come from the farm's own Hello.
The orch kept that design for the run, since the run's scope was closed.

## Idea

Key the per-tier override to the farm, once a hub can hold more than one farm:
either the farm sends its per-tier counts in its Hello from a setting on the farm machine,
or the hub's map gains the farm machine as a level, `gate.farm.tier_parallel.<farm machine>.<tier>`,
and the tier run reads the entry of the farm it holds.

# Farm update refusals name a working way forward and keep each build; per-tier counts keyed to the farm

`farm-refusals-and-tier-counts` · Task · bug, enhancement, farm, gate, config · draft

Depends on: [`farm-silence-and-parallel`](design-farm-silence-and-parallel.md)

Three farm findings from the reviews of `farm-self-update` and `farm-silence-and-parallel`, bundled by the operator (2026-12-02).

## Update refusals name a working way forward (bug)

The Code-Bouncer review of `farm-self-update` found that some of the farm server's update refusals tell the caller to start the farm again from its shortcut,
and that step does not resend the update.
Each update refusal names a way forward that brings the farm to the caller's build.

## The update record keeps each refused build (bug)

The same review found that the farm server's update record keeps only one refused build,
so a second refused build overwrites the first.
Keep each refused build in the update record, bounded, so the refusal a caller meets names its own build.

## Per-tier parallelism keyed to the farm

`farm-silence-and-parallel` built `gate.farm.tier_parallel` as one hub-side map keyed by tier alone.
It applies to whichever farm the hub holds, with the override on the hub machine's layer;
the default per-tier counts come from the farm's own Hello.
Key the per-tier override to the farm instead, so a second farm paired later does not inherit another farm's counts:
either the farm sends its per-tier counts in its Hello from a setting on the farm machine,
or the hub's map gains the farm machine as a level, `gate.farm.tier_parallel.<farm machine>.<tier>`,
and the tier run reads the entry of the farm it holds.
Discussion chooses between the two.

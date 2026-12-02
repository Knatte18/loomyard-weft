# Farm update refusals name a way forward; tier counts keyed per farm

Three fixes in the farm server (`internal/farmserve`) and the gate's farm caller (`internal/gatecli`, `internal/gateslot`).

## Update refusals name a working way forward

Three update refusals told the caller to start the farm again from its shortcut, and that step does not resend the update.
They are the failed temp-file creation, the failed rename of the server's own binary to the previous one, and the failed rename of the received binary into place.
Each cause lies on the farm machine, so the refusal now names the cause to fix there.
Its way forward is that the farm closes the caller's connection after `updateRetryAfter` (five minutes), and the caller's next connection sends the update again.
The server closes the connection at that time through `closeAt`, and the refusal text carries the closing time in RFC 3339.

A refusal after a failed probe keeps its way forward, which is to deploy a new build, since the same build fails again.

## The update record keeps each refused build

`update.json` held one refused build, so a second refusal overwrote the first and a caller of the first build met the second build's cause.
The record now holds `refused_builds`, a list of build and cause pairs, oldest first.
`refuse` replaces the cause of a build refused before and makes it the newest.
The list is bounded by `maxRefusedBuilds` (eight); a further refusal drops the oldest, and that build is then judged afresh when it is next sent.
A refusal now names the cause of the caller's own build.

The old `refused` and `cause` fields are no longer read.
A refusal recorded under them before this change is forgotten, and that build is probed again when it is next sent.

## `gate.farm.tier_parallel` is keyed to the farm

The key was one map of tier name to count, which every farm the hub held inherited.
It is now `gate.farm.tier_parallel.<farm machine>.<tier>`, where the farm machine is the name `lym gate status` shows.
The tier run reads the entry of the farm it holds (`farmTierRun` takes the machine name, which the placement now carries), and falls back to that farm's thread count from its Hello.
A farm paired later takes none of another farm's counts.

Decisions to check:

- The hub's map gained the farm machine as a level.
  The alternative, a per-tier setting on the farm machine sent in its Hello, was not taken, so the override stays on the hub machine's layer.
- A layer's entry for a farm replaces that farm's whole tier mapping from the layer below.
  A machine file sets every tier count it wants for that farm.
  This is documented in `docs/gate-farm.md` and the template.
- A count for a tier the hub does not declare is dropped with a warning, as before, and a farm left with no entry is left out.
  A farm entry that is no mapping fails to load, and the error shows `gate.farm.tier_parallel.<farm machine>.<tier>` as the shape.
- A reinterpretation, `gate-farm-tier-parallel-per-farm`, flags each entry of an existing `gate.yaml` that is a bare count under a tier name.
  It never rewrites the file, since the hub's file does not know the farm machine's name.
  Each flagged line names the per-farm form as the way forward.

## To check by hand

- A swap retry on a real farm machine: the retry-close test runs in the Linux integration tier, where the script probes run.
  Check that a failed rename closes the caller's connection after the wait and that its next connection resends the update.
- The refusal for a tier-only `gate.farm.tier_parallel` entry in `internal/gateslot/config.go`: it shows `gate.farm.tier_parallel.<farm machine>.<tier>` as its example key.
  Check that the example reads right for a `gate.yaml` in the old shape.
- A farm entry from a machine layer merges whole.
  Check that no layer is expected to add one tier to another layer's entry for the same farm.

## Merge danger

**Door:** one-way
**Blast radius:** farm

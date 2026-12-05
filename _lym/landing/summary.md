# machinecost measures under the area's restriction, with Neve's figures

`tools/machinecost probe -landlock` takes every measurement under the restriction a closed area puts on its processes:
the area's real Landlock ruleset and its seccomp filter, applied through `areaengine.Restrict` to the probe's own process before the first measurement.
Every process start, file operation and git step it times then inherits the restriction.
A report taken with the flag, compared with one taken without, shows what the restriction costs.

The report at `docs/research/platform/landlock-cost-2026-12.md` holds six runs on Neve:
three plain and three restricted, default counts, on kernel 7.3.0-1007-oem with Landlock ABI 11.

## What changed

- `internal/areacli` exports `RestrictionToMeasure`.
  It resolves the hub of the working directory's worktree and gathers that hub's area ruleset from its area file.
  When the hub has none, it uses the file `lym area init` would write, without writing it.
  It drops the rules whose path does not exist, since Landlock refuses them and no access falls under them,
  and it skips the checks that refuse to start an area.
  To share code, `gatherMachine`, `hostGeometry` and `writeInitialAreaFile` each gained a variant that takes the machine or the lym binary as an argument.
  `area init` still refuses a hub holding a local plugin marketplace; that check moved from the file builder into the writer.
- `tools/machinecost` gains the `-landlock` flag.
  It points `TMPDIR` at the area's temp root, the one temp folder the ruleset grants writes in, then restricts the process.
  Each report records the kernel's Landlock ABI and the restriction it ran under, and `compare` prints both sides' restriction.

## Findings on Neve

- A path lookup costs a fraction of a microsecond more under the restriction.
  `stat` read 0.7 to 0.9 µs plain and 1.0 to 1.1 µs restricted; a mkdir and rmdir pair read 15.8 to 19.1 µs and 19.9 to 28.2 µs.
  A 4 KiB write on an open file read 0.8 to 1.4 µs in both modes.
- No fixed per-start cost shows.
  A restricted `/bin/true` start read 3.0, 2.5 and 0.52 ms against 0.67, 0.61 and 1.59 ms plain.
  The third restricted run is faster than every plain one, so the first two runs' spread came from the machine's load.
  The 1-minute load average stayed between 26.8 and 34.4 on 12 cores.
- Under that load a per-start cost below about 1 ms cannot be told from noise.
  OSL-1046's half, and a repeat on a quiet Neve, are not part of this change.

## Design decisions

- The restricted mode applies the seccomp filter with the Landlock ruleset, as the area's launcher does, so the figures are for both together.
- The OSL-1046 runs wait on that machine's kernel and are left out.
- The report sits under `docs/research/platform/` with the research index's preamble, and links `docs/benchmarks/gate-test-xdr.md` for OSL-1046's figures.
  This follows the recorded decision; the original request had placed it beside that file.

## Merge danger

**Door:** two-way
**Blast radius:** area

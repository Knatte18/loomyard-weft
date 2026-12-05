# machinecost: add probe -landlock and report the area's cost on Neve

`tools/machinecost probe` gains a `-landlock` flag.
It puts the probe's own process under a closed area's restriction before the first measurement, so every process the probe starts inherits it.
A report taken with the flag, compared with one taken without, shows what the restriction costs per process start, file operation and git step.
A study of Neve's figures is added under `docs/research/platform/`.

Closes #357

## Why

The closed area's Landlock ruleset and seccomp filter were built and tested for whether they work, never for what they cost.
A test run opens and starts thousands of files and processes, and OSL-1046 already pays about 3 ms per process start that Neve does not.
Neve's kernel (7.3.0-1007-oem, Landlock ABI 11) can run the area, so this change measures that half.
OSL-1046's half waits on that machine's kernel and is not part of the change.

## What changes

- `tools/machinecost/landlock.go` is new.
  `restrictToArea` gathers the ruleset of the area of the hub whose worktree holds the working directory.
  It points `TMPDIR` at the area's temp root, the one temp folder the ruleset lets the probe write,
  then calls `areaengine.Restrict`, which applies the Landlock rules and the seccomp filter in one step.
- With `-landlock`, each `-dir` folder and the `-out` file must lie under the hub or the area's temp root.
  The probe also leaves the area root and the lym temp root behind when it exits.
- `ProbeConfig` records `landlock` and `landlock_rules`, and `Machine` records `landlock_abi`.
  `renderReport` and `renderComparison` print a `Restriction:` line, and the machine line names the Landlock ABI.
  Reports written before this change read back with `landlock` false and `landlock_abi` 0.
- `internal/areacli/measure.go` adds `RestrictionToMeasure`, which gathers the area's rules for a process that measures them.
  A hub with no area file gets the rules of the file `lym area init` would write, and that file is not written.
  It skips the start checks, such as the local plugin marketplace inside the hub, and drops any rule whose path does not exist.
  It does not restrict the caller.
- `gatherMachine`, `hostGeometry` and `writeInitialAreaFile` in `internal/areacli` are split so `RestrictionToMeasure` reuses their bodies:
  `gatherMachineFor` takes the lym binary as an argument, `hostGeometryOf` takes the gathered machine, and `initialAreaFile` builds the file without writing it.
  `lym area init` and the area start keep their behaviour.
- `docs/research/platform/landlock-cost-2026-12.md` is the study, indexed in `docs/research/README.md`.
  It states the machine, kernel and Landlock ABI, and links `docs/benchmarks/gate-test-xdr.md` for OSL-1046.

## Result

Three plain and three restricted runs alternated on Neve, with the probe's default counts, while the machine was busy (1-minute load 26.8 to 34.4 on 12 cores).
The restricted runs applied 31 Landlock rules and the seccomp filter, under one Landlock domain.
The study's findings:

- A `stat` costs 1.0 to 1.1 µs restricted against 0.7 to 0.9 µs plain; a mkdir and rmdir pair 19.9 to 28.2 µs against 15.8 to 19.1 µs.
  A 4 KiB write on an open file reads 0.8 to 1.4 µs in both modes.
- No fixed per-start cost shows: the third restricted `/bin/true` start (0.52 ms) beat every plain start, and children's CPU per start overlaps between the modes.
- The first run of a freshly linked binary is slower in every restricted run (8.3, 8.4 and 2.2 ms against 1.1, 1.8 and 1.3 ms plain).
  Three runs cannot say whether the restriction or the load caused the third run's gap.
- The figures cannot rank Neve against OSL-1046's 3 ms per start; a cost below about 1 ms cannot be told from the load.

## Design decisions

- The restriction is applied to the probe process itself, not to a child, so the same process-start, file-operation and git workloads run unchanged in both modes.
- `RestrictionToMeasure` lives in `internal/areacli` because the gathering of an area's geometry and machine facts is private there.
  Landlock and seccomp are applied by `areaengine.Restrict` alone.
- A nested role domain is not measured.

## To check by hand

- Finding 1 of `docs/research/platform/landlock-cost-2026-12.md` states a per-lookup rise (about 0.1 to 0.4 µs per `stat`, 1 to 12 µs per mkdir and rmdir pair) from three runs under heavy load.
  Check that the figure is worded as what three runs show, not as a measured constant.
- The probe was not run again after the last wording changes to the study; its figures are those of the six runs it records.
- The 2-mode by 3-repeat run was done on Neve only; nothing was run on OSL-1046.

## Merge danger

**Door:** two-way
**Blast radius:** areacli

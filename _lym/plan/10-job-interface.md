# Card 10 — job-interface

**Create:**
- `lymnet/farmjob/farmjob.go`
- `plan:lymnet/farmjob#Jobs` -> `type Jobs interface`
- `plan:lymnet/farmjob#Job` -> `type Job struct`
- `plan:lymnet/farmjob#Overrides` -> `type Overrides struct`
- `plan:lymnet/farmjob#Guards` -> `type Guards struct`
- `plan:lymnet/farmjob#Prebuild` -> `type Prebuild struct`

**Edit:**
- `docs/overview.md`
- `plan:cmd/lym#TestFarmRunRoute`

**After:**
- `8-farmwire-move`

**Intent:** Declare the job interface, the one seam through which the farm runs a tier's commands: a job goes in as a tree, its commands and its toolchain, and a result comes out.
It is a farm-layer package of its own, so the starter package of the module's tests can implement it without importing the farm server.

`Jobs` has three methods:

- `Run(ctx context.Context, job Job, output io.Writer) farmwire.RunResult` runs the job and returns its result frame's content.
  A job that cannot run names why in `Refusal`.
  The end of `ctx` ends every process of the job.
- `RemovePrebuilt(path string) bool` removes the binary at `path` from a store of prebuilt binaries and reports whether it did; it removes none a job holds.
- `IsPrebuiltHold(path string) bool` reports whether a file of such a store is the mark by which a job holds a binary, which a trim leaves alone.

The last two belong to the same implementer, since only it knows how its prebuild keeps and holds a binary.

`Job` holds:

- `Tier`, `Tree` and `Commands []farmwire.TierCommand`, each command with its whole environment;
- `Toolchain`, the path of the toolchain program the run uses.
  Each command's `PATH` already opens with its directory, so an implementer reads the field only to build with it;
- `Final Overrides`, the entries to set, the names to unset and the flags to append to `GOFLAGS`, which win over every command's environment;
- `Guards`, the request's `PipeWaitDelay`, `SamplePeriod`, `BusyQuit` window and `MemoryQuit` limit, and the switches `Watching` and `MemoryGuarding` that turn the two guards on;
- `Timeout`;
- `Prebuild *Prebuild`, nil for none: the build's parallel, the store's directory, the build's environment, and the caller's revision and modified mark;
- `FirstPassed func()`, called once the first command passed and before the next starts.

Every field is data the caller's request or the farm's run directory gives, and the package doc comment says which side owns which.
The package imports the standard library and `lymnet/farmwire` only.
`TestFarmRunRoute`'s allowed list gains `lymnet/farmjob/`, and `docs/overview.md`'s tree a line for the package.

A declaration with no behaviour; the card that implements it carries its contract test.

**ImpactSummary:** One new package and one allowed importer of the protocol.

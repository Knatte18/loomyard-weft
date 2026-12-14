# Card 11 — static-lym-build

**Create:**
- `plan:tools/deploy#TestBuildCommand_ProductionLymLinksStatically` -> `func TestBuildCommand_ProductionLymLinksStatically(t *testing.T)`

**Edit:**
- `tools/deploy#buildProgram`
- `tools/deploy#programs` -> `func programs(dev bool) []buildProgram`
- `tools/deploy#buildCommand`
- `tools/deploy#run`
- `tools/deploy#TestBuildCommand_FarmIsStatic`
- `tools/deploy#TestInstallPrograms_WritesTheFarmFirstAndStopsOnAFailedBuild`

**Intent:** Link the production `lym` statically (D2).

`buildProgram` gains its build tags and its extra link flags.
`programs(dev)` gives the production `lym` cgo on, the tags `netgo,osusergo`, and `-linkmode external -extldflags -static` beside the channel stamp, as named constants;
the dev build and `lymfarm`, the static `CGO_ENABLED=0` build, stay as they are.
`buildCommand` adds `-trimpath`, `-tags` and the program's link flags to the `go build` it returns; the `-X ...buildinfo.Channel=` literals `TestLdflagsPath_MatchesBuildinfoChannel` reads stay in `main.go`.
`run` and the two tests call `programs` with the deploy's mode.

`TestBuildCommand_ProductionLymLinksStatically`, tier0, is one table over the commands `buildCommand` returns, built without running them:
the production `lym` row asserts that its argv holds `-trimpath`, `-tags netgo,osusergo` and an `-ldflags` value holding `-linkmode external -extldflags -static`, and its environment `CGO_ENABLED=1`;
the dev `lym` row and the `lymfarm` row assert that they carry none of the static flags.
`TestBuildCommand_FarmIsStatic` stays the tier1 test that builds the farm server.
It spawns nothing and adds no measurable time to a tier0 run.

The Review criterion's container check is this card's too: the implementer builds the production `lym` with this card's command,
runs `lym quarry toc` on a Go source file of a repository checkout mounted inside a container of an older distribution's userland, run from that checkout,
and records the command, the image and the output observed in the card's commit message body, which the change description carries.
The install probe guards the same parse on each receiver (D6).

**ImpactSummary:** All within tools/deploy: one re-signed function with three callers, all listed; lymfarm's and the dev build's commands are unchanged.

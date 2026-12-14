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

The Review criterion's container check is not run while implementing: the operator runs it later, on a machine with a container tool.
The doc comment of `TestBuildCommand_ProductionLymLinksStatically` carries what that run needs, so the diff holds it.
It says that the test checks the build flags only, and that the static `lym`'s parse on an older userland is checked by hand.
It gives the image `buildpack-deps:bullseye-scm`, an older userland that holds the git the query needs,
and, as an indented code block, the command,
with `<checkout>` a plain clone of the repository and `<lym>` the production `lym`:
`docker run --rm -v <checkout>:/src -v <lym>:/usr/local/bin/lym:ro -w /src buildpack-deps:bullseye-scm sh -c 'git config --global --add safe.directory /src && lym quarry toc internal/lymdirs/dirs.go'`.
The code block splits that command with shell `\` continuations into lines under 120 characters,
since the comment lint's length limit covers indented code too.
The install probe guards the same parse on each receiver (D6).

**ImpactSummary:** All within tools/deploy: one re-signed function with three callers, all listed; lymfarm's and the dev build's commands are unchanged.

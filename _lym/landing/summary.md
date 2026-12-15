# Build the dev lym statically outside macOS

A dev hub sends its own lym to a gate farm machine, which runs it as `lym farm serve`.
`tools/deploy` built that dev lym dynamically, while the production lym was already static.
A farm machine whose C library differs from the dev machine's could therefore refuse the server.

`lymProgram` in `tools/deploy/main.go` now sets `staticBuildTags` and `staticLinkFlags` whenever `runtime.GOOS != "darwin"`, for a production and a dev deploy alike.
Its `dev` parameter is gone, since the program no longer depends on it; `run` still passes the dev channel stamp through `ldflags`.
On macOS the linker builds no static executable, so both builds stay dynamic there.
`tools/deploy/doc.go` now says every lym built outside macOS is static, and that a dev hub's lym can serve a farm.

## Tests

`TestBuildCommand_ProductionLymLinksStatically` is now `TestBuildCommand_LymLinksStatically`.
Its production and dev subtests collapsed into one check, because both deploys build the same program.
It pins `CGO_ENABLED=1` on both platforms, the static argv on Linux and the plain argv on macOS.
Its doc comment keeps the by-hand check that the static lym parses source on an older userland, with `<lym>` now any deployed lym.

## Build time

These figures come from a manual run on one machine, kept in no record or file of the repository.
The commands were the plain dev-stamped `go build -o /dev/null ./cmd/lym` against the argv `buildCommand` gives on Linux,
which adds `-trimpath -tags netgo,osusergo` and appends `-linkmode external -extldflags -static` to `-ldflags`.
Each cold run used a fresh empty `GOCACHE`; the warm runs used the populated cache, three runs per build:

| Build | Cold cache | Warm cache |
| --- | --- | --- |
| Dynamic (before) | 32.46 s | 2.98 s, 2.99 s, 3.09 s |
| Static (after) | 35.24 s | 3.24 s, 3.06 s, 3.09 s |

The warm runs average about 3.02 s dynamic and about 3.13 s static, a difference within run-to-run noise.
The cold run is about 3 s slower static.
The cold cost should be paid once per machine, since the static variant should compile every package again under its own tags; no run checked this.

## To check by hand

- The timings above came from the equivalent `go build` argv, not from timing `go run ./tools/deploy -dev` itself.
  Run that once and compare its `Building lym @ ...` step with the table.
- The by-hand check in the test's doc comment, running the static lym in the `buildpack-deps:bullseye-scm` image, was not run for a dev build.

## Merge danger

**Door:** two-way
**Blast radius:** deploy

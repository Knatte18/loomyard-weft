# Build the dev lym statically outside macOS

A gate farm machine runs the sending hub's lym as its farm server, and a dev hub's lym is the one `go run ./tools/deploy -dev` builds.
That dev build linked its C library dynamically, while the production build was already static,
so a farm machine whose C library differs from the dev machine's could refuse a dev hub's server.

## Changes

- `tools/deploy/main.go`: `lymProgram` applies the static build tags (`netgo,osusergo`) and link flags (`-linkmode external -extldflags -static`) to every lym build outside macOS, dev included.
  It no longer takes a `dev` parameter, since nothing in the build differs by it; the channel stamp in `-ldflags` still tells a dev build from a production one.
- `tools/deploy/main_test.go`: `TestBuildCommand_ProductionLymLinksStatically` becomes `TestBuildCommand_LymLinksStatically`.
  With one build left, the production and dev rows collapse into one check of the static argv and `CGO_ENABLED=1`.
- `tools/deploy/doc.go`: the package doc says every lym the deploy builds outside macOS, production or dev, is linked statically, and why a dev build reaches the farm.

## Design decisions

- The `dev` parameter of `lymProgram` is removed rather than kept unused, so the test no longer has separate production and dev rows.
  Both would now pin the same argv.

## Build time

Builds of `./cmd/lym` with `CGO_ENABLED=1`, the dev channel stamp and `-o /dev/null`, on one 12-core Linux machine with Go 1.26.8, on a warm build cache:

| Build | Run 1 | Run 2 | Run 3 |
|---|---|---|---|
| Dynamic (before) | 3.05 s | 3.19 s | 3.30 s |
| Static (after) | 3.20 s | 2.97 s | 3.02 s |

The static build is no slower on a warm cache.
The static build's first run (3.18 s) did not show the one-off recompile that `-trimpath` and the tags bring.
The cache already held that variant's packages from earlier production builds on this machine.
On a machine that has never built production lym, the first static dev build recompiles every package once.

## Merge danger

**Door:** two-way
**Blast radius:** deploy

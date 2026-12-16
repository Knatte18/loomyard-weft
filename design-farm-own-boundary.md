# Give the farm code its own boundary and test suite

`farm-own-boundary` · Note · feature, farm

## Seen

The farm's code, peers, keys, SSH entry, transport, listener, server and sandbox,
is spread over several packages that reach into the rest of lym.
Testing it means building and running the whole tool,
while its contract with the rest of lym is narrow: a job goes in, as code, a command and a toolchain, and a result comes out.

## Idea

Gather the farm, peer and transport code into one package tree that imports nothing else of lym
but a small job interface the gate side implements.
Give that tree its own fast test suite, built on `internal/testkit/farmkit` and a real sshd in a container,
that runs with no hub, run, board or tmux.

Make the tree a Go module of its own, with its own `go.mod`, in this repository,
so it cannot import lym's `internal/` packages and the compiler holds the boundary.

Keep it in this repository for now.
Split it into a repository of its own only once the boundary has held and something besides lym needs it:
the farm server is the `lym` binary itself, with its signed releases, self-update and toolchains,
so a split earlier would mean versioning two repositories in step.

No new behaviour: this is a restructuring that the start-and-go peer work builds on.

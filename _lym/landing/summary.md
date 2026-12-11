# Test what the farm listener accepts from a tented session

A tented session reaches the farm listener's unix socket like any other process of the user.
This change pins, with a test, what the listener answers such a peer today.
No listener code changes.

## What changes

`internal/farmlisten/tentpeer_linux_test.go` adds `TestSocket_TentedPeer`.
Each case dials the socket from a child process in its own user and network namespace, the clone a tented session runs in.
The child is the test binary run again, started from `TestMain` through `runTentPeerWhenAsked`.
It dials the socket and hands the connection back over descriptor 3, so the test writes and reads on the peer's own connection.
The cases pin these answers:

- A lease request with the current protocol gets an answer; with no farm connected it is a refusal naming that.
- A lease request of another protocol is refused with a refusal naming both protocols.
- A run request with no lease, a provision frame, an update request, a lease request with no body, an unknown frame kind
  and a line that is no JSON, such as a config-change text, each close the connection with no answer.

The protocol-refusal test moves out of `socket_test.go` into this table, with the same assertions.
`tentpeer_other_test.go` stubs `runTentPeerWhenAsked` off Linux.
The test skips on a host that refuses an unprivileged network namespace.

`internal/farmlisten/doc.go` now states these closing rules and the gap below.

## Design decisions

The listener does not refuse a lease request that names another worktree, and it does not render a run's commands itself.
A run request is accepted after a grant whatever commands it carries.
The test pins what the listener refuses today and builds no enforcement.
A check of the peer's credentials (`SO_PEERCRED`) against the worktree in the lease request,
and commands rendered by the listener rather than sent by the caller, are not in this change.
The `doc.go` text records both as not done.

## To check by hand

- Run `TestSocket_TentedPeer` on a host that allows unprivileged user namespaces, and confirm no case skips.
  On a host that refuses them every case skips, so a green run there pins nothing.

## Merge danger

**Door:** two-way
**Blast radius:** farmlisten

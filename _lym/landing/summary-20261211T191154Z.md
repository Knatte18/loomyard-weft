# Pin what the farm listener's socket answers a peer in its own namespaces

A confined session runs in a user and network namespace of its own, and its policy lets it connect to the farm listener's unix socket.
`TestSocket_TentedPeer` in `internal/farmlisten` connects from such a peer and pins what the listener answers it:

- a lease request of this build's protocol is answered, with no farm connected a refusal naming that;
- a lease request of another protocol is refused, naming both protocol versions;
- a first message of any other kind is closed with no answer: a run request carrying its own command line,
  a provision, an update request, a lease request with no request, an unknown kind and a line that is no JSON.

The peer is the test binary run again in a fresh user and network namespace.
It dials the socket and hands the connection back over an inherited socket pair, so the test drives a connection the listener accepted from the namespaced process.
A host that refuses an unprivileged network namespace skips the test.

## Design decisions

- The test pins today's behaviour and adds no enforcement.
  The listener does not check the worktree a lease request names against the connecting process, and it relays the caller's own command lines.
  Refusing those would change the socket protocol and the lease client.
  A confined session can already run any code on the farm through its own tree's tests, so a command check would bound little beside the farm's sandbox.
  The peer-worktree check and listener-rendered commands are filed as a follow-up.
- The protocol case moves out of `TestSocket` into the new test, so one test holds it.
- The package doc's gate-call section now states that a first message that is no lease request closes the connection,
  and that the listener checks neither the worktree a request names nor the commands of a run.

## Merge danger

**Door:** two-way
**Blast radius:** farmlisten

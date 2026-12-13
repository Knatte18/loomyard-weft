# Check the farm socket peer's worktree and render its tier commands in the listener

`farm-socket-peer-checks` · Task · enhancement, farm, gate · starting · Worktree-Create

Depends on: [`tented-verbs-via-broker`](design-tented-verbs-via-broker.md)

## Seen

A tented session reaches the farm listener's unix socket. The listener (internal/farmlisten/socket.go) does not check the worktree a LeaseRequest names against the connecting process: it is a free-text label for the queue report. A RunRequest carries the caller's own shell lines, which the listener relays as sent, checking only the toolchain version. TestSocket_TentedPeer in internal/farmlisten pins what a tented peer gets today.

## Idea

Read the peer by SO_PEERCRED and refuse a LeaseRequest whose worktree is not the peer's own. Have the listener render a tier's commands from the hub config for that worktree, so a request carrying its own command lines is refused. Both change the socket protocol and gateslot's lease path. A tented session can already run any code on the farm through its own tree's tests, so weigh what the command check bounds against the farm sandbox before taking it on.
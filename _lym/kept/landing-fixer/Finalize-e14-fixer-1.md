verdict: fixed

## Parent changes

## Fixes

- 1292c7d01 `farmstart: keep the sshd container's ephemeral ports above the peer ports` fixes `TestARevokedKeysHeldForwardKeepsItsPortsParked` in `lymnet/farmserve`. A proxied connection into the sshd test container took 127.0.0.1:42102 as its own local port. That port is a pinned peer port, so the remote forward sshd bound on it failed with `bind [127.0.0.1]:42102: Address already in use`. Before it starts sshd, the container's init now sets the namespace's `ip_local_port_range` to start at `netdirs.PeerPortLast+1` (43000). Tier 2 of `./lymnet/farmserve` ran both sshd tests three times (`-count=3`) and they passed. Tier 2 of `./lymnet/farmserve ./lymnet/testkit/farmstart ./lymnet/farmcaller` also passed: 551 passed, 0 failed, and every test the farm skipped ran on this machine. The failure is a test-harness race, and none of the task's changes caused it. A real farm machine's ephemeral range (32768–60999 by default) covers the pinned peer ports 42100–42999 too, so the same collision may happen in production. That is outside this finalize fix, and no change was made for it.

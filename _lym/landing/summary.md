# Opt a machine into peering with `lym peer join` and a role

A machine now joins with one command, `lym peer join`, run by the operator at a terminal.
Joined machines of one tailnet user then learn and link each other with no offer, pairing code or approval.
This replaces the two-sided approval that every pair of machines needed.

What changes for the operator:

- A first join with no flags links the machine and lets no test run pass; a later join changes only what its flags name.
  `--send` lets its hubs send runs, `--farm-for all|none|<machine>,…` says whose runs it takes,
  `--slots` sets one run-slot pool shared by all senders, and `--trust-orch` names the linked machines whose orch is obeyed.
  Mail over a link from any other machine is marked untrusted.
  Mail over the Slack relay keeps its trust, but once a machine approved with `lym approve` also links,
  the copy that arrives first keeps its mark,
  so name that machine with `--trust-orch` to keep obeying its orch.
- `lym peer join --ssh <destination>` also links a machine over the operator's own SSH login,
  through `lym peer admit` on the far side.
  Such a link carries releases and mail, and test runs pass only once both machines are on one tailnet.
- `lym peer leave`, `block` and `forget` take machines out.
  `lym peer list` shows the role, each link and the runs possible each way, with the way forward for each that is not.
- `lym peer offer`, `approve`, `revoke`, `serve on|off` and the old groundwork `join` are gone.

A machine paired by an earlier build reads as not joined, and its first join drops the old approvals, keys and key lines.
A peer service of this build does not speak to an earlier one,
so the farm is down from the first machine's upgrade until both ends have joined.

Not included: joining by a name found on the local network, `--relay`, and encryption of the farm connections.
The farm connections travel as before.

## Design decisions

- Each machine enforces its own half of the role: the sender when it places a run, the farm at every lease.
  A farm still refuses a hub unless the sender's `gate.farm.peers` names that farm for it.
- A new machine is let in on the tailnet's word for its address, or on the operator's SSH login.
  After that it must prove its recorded key on every connection, and the link is encrypted and authenticated.
  A new key under a known name is never taken by itself.
- Joining on the new machine is enough; no existing member confirms it.
  Whoever can add an untagged node to the operator's tailnet user, or send from a node listed there,
  can therefore add a machine that:
  - runs code, sandboxed, on every machine with `--farm-for all`;
  - as a farm that a hub's `gate.farm.peers` or `gate.farm.ssh` names, receives that hub's code,
    can answer with false passes and can send files back into the sender's worktree;
  - as a sender, names distribution packages that a farm-user machine's root script installs at its next run.

  It cannot install a release, instruct an agent or log in anywhere.
- No background exchange pins a release key: only a join's yes or `lym machine release trust` does.
- A WSL distribution with no `tailscale` of its own reads its Windows host's tailnet status,
  handed in each minute by a new scheduled task.
  An existing WSL farm runs its Windows script once more.
- Behind the WSL port proxy, any process that reaches the port can make the distribution keep key files,
  and nothing bounds their number.

## To check

Not run on real machines:

- A third machine on the tailnet joins, and both others list it within two minutes with no step on them.
- A blocked machine's next call is refused and names the block.
- The Windows status task on a WSL host.
- A real `ssh` session for a link over SSH, including that a block reaches the far side before the session ends.
  The test uses a stand-in for `ssh`.

Test coverage to know of:

- The two-service test of a blocked machine returning under a new name, in
  `lymnet/peerservice/meeting_integration_test.go`, keeps the old key.
  Blocking by node ID under a new name and key is covered only by the table in `lymnet/peerengine/pending_test.go`.

Changed tests that were not run:

- `cmd/lym`:
  `go test ./cmd/lym -run '^(TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor|TestNetworkModule_EachConcernHasItsOwner|TestRemovedVerbs_NamedNowhere)$'`
- `internal/gatecli`:
  `LYM_TEST_TIER=1 go test ./internal/gatecli -run '^(TestFarmLeaseFlowsOnOneLiveFarm|TestFarmListenerLifeCycle|TestFarmWorktreeFlowsOnOneLiveFarm|TestPeerLinkFlows)$'`

## Merge danger

**Door:** one-way
**Blast radius:** farm

# Support log — one opt-in per machine

## Interview

Autonomous run with no advisors: the writer asked and answered each question from the board entry, the code and the docs.

1. **What does one opt-in have to replace?** Four lookups over the code gave today's steps:
   `lym peer start`, an offer and an approval on each side, hubs and slots per approval, `gate.farm.peers`, `gate.farm.transport` and `lym gate farm pair`.
   The entry wants all of these gone, so the role goes into the verb and the rest is derived (D1, D12, D14).
2. **Can links form by themselves with today's exchange?** No.
   The exchange has no proof of a key, and the name is self-declared.
   A WSL distribution accepts every connection, since the port proxy hides the source.
   Septim is such a machine, so automatic links there would admit anyone who reaches the port (D3, D4).
3. **Can one SSH login carry runs both ways today?** No.
   A farm-user farm needs the sender to log in, and an own-user farm needs to log in to the sender.
   That asymmetry is why the entry's "whichever can log in" needs D6 and D7.
4. **What else does an approval grant today?** Trusted orch mail to any hub on the machine, and the release key pinned on first approval.
   Neither may come from an automatic link (D10, D11).
5. **Why is swap refused?** The probe's comment says a run's files live in memory and swap would page them to disk.
   No farm path sets a cgroup swap limit or `noswap`.
   `noswap` was tried in an unprivileged namespace and refused, so the cgroup limit is the way (D13).
6. **What happens to Neve and Septim when the release arrives?**
   It installs by itself, so the record must be read as a role and old links must carry the release (D15).
7. **Lens review.** Six forks reported; one line per finding, merged where several lenses found the same.
   - existing-paths, bound-breaker: the swap probe runs before the unit, in the caller's cgroup. Fixed in D13.
   - walkthrough: two WSL distributions never hand each other a key. Fixed in D4.
   - bound-breaker, interactions, walkthrough: `--trust-orch` and `--farm-for` go to whoever claims the name first.
     Fixed in D1, bound to a shown machine's key.
   - interactions, walkthrough: a pair joined over SSH alone is cut off by the upgrade. Fixed in D15, which names the one step.
   - interactions, existing-paths, bound-breaker: a stopped farm-user server has no starter after the upgrade.
     Fixed in D7: today's `KeyLines` admits an entry with no hub, and `release-install` runs no `lym`.
   - interactions, walkthrough: the join's first round comes before its yes. Fixed in D11.
   - interactions, walkthrough, leanness: `block --remove` had two meanings. Fixed in D8 with `lym peer forget`.
   - existing-paths: the shell guard's row names only removed verbs. Fixed in D1 and D8.
   - existing-paths: `leave` is undone at boot, and `lym machine start` goes by accepted hubs. Fixed in D1 and D2.
   - existing-paths: a renamed machine is not handled. Fixed in D3.
   - existing-paths, bound-breaker, interactions: drop entries cut off older builds and leave machine files.
     Fixed in D12, which keeps the keys unread.
   - bound-breaker: D15 widened the reach. Fixed for hubs a farm accepted; the sender's widening is stated.
   - bound-breaker: a proof frame would end a link to an older build. Fixed in D15 with added fields.
   - board-scope: the ban on farm gates was put on the building run. Fixed in Constraints.
   - board-scope: D15's skew rule contradicted `farm-faults-are-infra-faults`. Fixed, D15 defers to it.
   - board-scope: the reverse SSH case takes two commands, and the trial lacked it. Fixed in D5 and the trial.
   - board-scope, interactions, walkthrough: the WSL claim was too wide and the order on a new WSL farm unsaid. Fixed in D4.
   - interactions: no stop for a farm-user server, no node id on old peers, blocks after a leave, the first join on an old record.
     Fixed in D7, D3, D1 and D15.
   - interactions, walkthrough: the swap way forward did not fit a farm-user server. Fixed in D13.
   - walkthrough: a block could end a granted run, and two release routes met. Fixed in D8 and D7.
   - existing-paths: the RAM root follows the caps, and other modules' texts name old verbs. Fixed in D9 and a review check.
   - bound-breaker: packages in the root script, the far side of `--ssh`, a node added anew.
     Fixed in Open risks, D5 and D8 as stated bounds.
   - leanness: the RAM floor, the crash retry, the trial's place, the repeated lines and the narrow `--own-user`.
     Fixed as proposed, except that D14 keeps the rows for `revoke` and `serve`, since the table is the one list of replacements.
   - leanness: `lym gate farm replace-listener` should be in D14. Rejected: the hub's listener stays, and so does its restart.

## Rejected alternatives

- **Automatic approval on top of today's exchange.** Smallest change, but it trusts a self-declared name and leaves the WSL bound open.
- **Tailscale inside each WSL distribution as the required setup.** It gives true source addresses, but asks for a second login per machine and a second node; it works where the operator has it.
- **An SSH reverse forward for each direction.** It keeps pinned ports, parked ports and `permitlisten`, and still needs a login to the farm user.
- **Keeping the direct TCP listener for tailnet peers.** It leaves two transports with different refusals, a firewall port per hub, and `farmwire` in clear on a LAN.
- **A root-owned system unit for the farm user's server.** The operator's peer service could not restart or swap it without root.
- **Keeping `gate.farm.peers` as an optional filter.** The entry says new machines need no naming in the hub; `lym peer block` covers the exception.
- **Dropping the swap probe in own-user mode.** Simple, but it writes a sender's tree to the farm's disk without saying so.
- **Slot caps per peer kept as an option.** Nobody asked for it, and the pool bounds the machine.
- **A single yes from a group member as the design.** The entry reserves the choice; the record states what it adds.

## Review rounds

_No rounds yet._

## Question ledger

- Open, the operator's: is the new machine's opt-in enough? Designed for yes, as the entry says.
- Answered by the parent: does `machine-start-fa-followup-a9db22` still run?
  The record's added entry "The queued peer fixes keep their place until this design is approved" says when.
- Auto-pick: `lym peer join` is the verb, taking over the name of the groundwork verb, which loses its purpose.
- Auto-pick: the flags say `--send` and `--farm-for`, since the glossary calls the running machine a farm, not a runner.
- Auto-pick: links form between all opted-in machines, also two that only send, so releases and mail reach both.
- Auto-pick: a peer's orch mail is untrusted unless named (D10).
- Auto-pick: the release key is pinned only inside a join (D11).
- Auto-pick: one slot pool in place of caps per peer (D9).
- Auto-pick: a WSL machine gets its tailnet status from a scheduled task of its own on the Windows host (D4).
- Auto-pick: today's records read as a role with the same reach (D15).

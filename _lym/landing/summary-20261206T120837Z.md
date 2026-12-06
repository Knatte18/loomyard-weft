# Print an area's inside folders and outside reach as one contract

A closed area's interface was spread over the ruleset's raw Landlock rights and the package docs.
`lym area show` now also prints a `contract` field, computed from the same ruleset the area applies.

- **Inside:** each path a process may read, execute or write, and the one folder where it may make its own sockets.
- **Outside:** the supervisor's host exits, each with what it does on the host;
  the unix sockets it may connect to;
  the network, which stays open;
  and its signals, which reach only processes of its own domain.

The contract comes twice: once for the hub's domain, and once for a task worktree's session narrowed below it.
`--task <worktree>` names that worktree, and without it the contract says `<task>`.
`docs/area-contract.md` states the contract for a reader who has never used lym,
and points at the command for the exact lists of one hub on one machine.

## Design decisions

- `areaengine.ContractOf` is a pure function of a ruleset.
  It puts each rule into one list, by the widest right the rule grants: write, then execute, then read, then making sockets.
  A rule that grants connecting also goes into `connect`.
  The hub's contract and the session's contract come from the same function, so neither list is written by hand.
- The host exits are a table beside the supervisor's verbs.
  A test makes the table list every served verb except `attach-scope`, which refuses every caller with a seccomp filter.
  A verb added to the supervisor then fails that test until the contract states it.
- The session contract runs `SessionRuleset` over paths built from the hub's layout alone,
  because a process outside the area reads nothing under the hub root except through the no-link openers.
  The session's git directories and the area's run directory are known only to such a read, or chosen when the supervisor starts.
  The contract names those two in angle brackets.
  It names the farm directory whether or not it exists yet, though a session is granted the farm directory only once it exists.
- The session contract carries the hub-wide roles whose sessions keep the hub's domain, read from the list the session verb narrows by.
- The doc page describes each list by kind and names no single host exit or path, so it does not go stale when the ruleset changes.

## Testing

`TestContractOf` checks the exact inside lists and connect list of a fixed geometry's ruleset.
It also checks that the host exits list every served verb but `attach-scope`, once each.

## Merge danger

**Door:** two-way
**Blast radius:** area

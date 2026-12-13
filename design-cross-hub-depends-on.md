# Let depends_on name another hub entry

`cross-hub-depends-on` · Note · feature, board

## Seen

`depends_on` names only entries of the hub's own board.
An entry that waits on another hub's work says so in its body alone, such as "Waits on tenter's tag `v0.4.0`; ten:orch mails it",
so the README's After column, `lym board list --text` and the dobby's start order show no wait,
and the orch learns of the landing only if the other hub's orch remembers to mail it.
On loomyard's board on 2026-12-13 several notes waited on tenter or quarry entries this way.

## Idea

- `depends_on` also takes an entry of another hub, written `<hub shortname>:<slug>`, such as `ten:standing-approval`,
  with the shortnames `lym creel hubs` lists.
- The board shows it in After and in `list --text` like a local dependency, with its hub prefix.
- The waiting hub's dobby reads the other hub's board; nothing is written to the other hub and it sends no mail.
  - Only a hub `lym creel hubs` lists may be named; any other prefix is refused at write.
  - A hub on this machine is read from its Bolt checkout through the hub registry;
    a hub on another machine from its Bolt repository's origin, fetched on the dobby's queue pass, with no polling of its own.
  - The dobby records the entry's state when it first reads it.
    Done ends the wait.
    An entry gone without having been seen done keeps the wait and becomes an item for the orch, since it may have been removed unbuilt.
    A hub or entry that cannot be read keeps the wait and shows it as unread.
- Considered and dropped: the other hub notifying the waiting hubs on landing, which needs a write into a hub the waiting side does not own (operator, 2026-12-13).
- The dobby treats an open foreign dependency like a local one for a task's start,
  and posts a line to the orch when one lands, as it does for `land_notice`.
- A wait on something that is no board entry, such as a release tag, names the entry that makes it, such as tenter's `release-v0-4-0`.

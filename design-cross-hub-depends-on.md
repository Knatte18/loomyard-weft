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
- Whether it is done is read from the other hub's board at the hub's origin, never from mail:
  done when that entry is done or gone after landing.
  A hub or entry that cannot be read keeps the wait and shows it as unread.
- The dobby treats an open foreign dependency like a local one for a task's start,
  and posts a line to the orch when one lands, as it does for `land_notice`.
- A wait on something that is no board entry, such as a release tag, names the entry that makes it, such as tenter's `release-v0-4-0`.

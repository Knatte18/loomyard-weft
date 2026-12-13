## Goal

```markdown
## Seen

`depends_on` names only entries of the hub's own board.
An entry that waits on another hub's work says so in its body alone, such as "Waits on tenter's tag `v0.4.0`; ten:orch mails it",
so the README's After column, `lym board list --text` and the dobby's start order show no wait,
and the orch learns of the landing only if the other hub's orch remembers to mail it.
Steps only the operator can take, such as `lym tenter approve` or a manual trial, live in the orch note or the chat and drown there.
On loomyard's board on 2026-12-13 several entries waited on tenter or quarry entries or on the operator this way.

## Decision (operator, 2026-12-13)

### Entries of another hub

- `depends_on` also takes an entry of another hub, written `<hub shortname>:<slug>`, such as `ten:standing-approval`.
  The slug is what is stored, since a handle changes when a note is promoted.
- The After column and `list --text` show it by the other hub's current handle, such as `ten:T3`, never by its slug.
- The waiting hub's dobby reads the other hub's board; nothing is written to the other hub and it sends no mail.
  - Only a hub `lym creel hubs` lists may be named; any other prefix is refused at write.
  - A hub on this machine is read from its Bolt checkout through the hub registry;
    a hub on another machine from its Bolt repository's origin, fetched on the dobby's queue pass, with no polling of its own.
  - The dobby records the entry's state and handle when it reads it.
    Done ends the wait.
    An entry gone without having been seen done keeps the wait and becomes an item for the orch, since it may have been removed unbuilt.
    A hub or entry that cannot be read keeps the wait and shows it as unread, with the last handle seen.
- The dobby treats an open foreign dependency like a local one for a task's start,
  and posts a line to the orch when one lands, as it does for `land_notice`.
- A wait on something that is no board entry, such as a release tag, names the entry that makes it, such as tenter's `release-v0-4-0`.
- Dropped: the other hub notifying the waiting hubs on landing, which needs a write into a hub the waiting side does not own.

### Steps for the operator

- A new built-in note type `user`, handle letter `U`: one step only the operator can take, such as approving a tenter policy or running a trial by hand.
  `O` is not used, since `O1` reads as `01`.
- A `user` note never runs and is never promoted; an entry waits on it through `depends_on` like on any local entry, shown as `U2` in After.
- The operator closes it when done, or the orch on the operator's word or once it sees the step done, such as an approval that now passes.
  Closing it ends the wait like a landing.
- `lym board list --text` with a filter for the type, such as `--label user`, is the operator's list of what waits on them.
- The orch files one when a run, a trial or a note waits on the operator, in place of keeping it in the orch note or the chat.
- The orch role and board policy say so.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - other-machine-hub-origin-read-not-built (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-fbb1a2 -->
- Ruled by parent on 2026-12-13, on finding F3: Keep the other-machine origin read unbuilt: only hubs lym creel hubs lists may be named, so the case cannot arise; the operator dropped follow-up foreign-wait-origin-read on 2026-12-13 as too rare to build
<!-- /lym:ruling parent-fbb1a2 -->

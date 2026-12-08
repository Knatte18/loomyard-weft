# Autonomy: offer each draft once, after a quiet window, batched

The autonomy module mailed the orch a draft offer on every board write to a draft task.
When the orch promoted eight notes to draft tasks, set each one's profile, chained two with `set-deps` and released all eight within two minutes,
the module sent fifteen `draft-offer` forwards, two or three per task, all stale on arrival.
The cause: `offerDrafts` mailed an offer as soon as a draft's fingerprint differed from the one the relay record held,
so each write to a fresh draft produced its own immediate offer.

## What changes

- **Quiet window.**
  An offer goes out only once its entries have stood unchanged for `offerQuietWindow` (ten minutes), as the module's ticks read them.
  The relay record gains `pending_offers`, mapping each waiting offer's slug to its fingerprint and the tick that first read it.
  A write within the window changes the fingerprint and starts the wait again, mailing nothing;
  a draft released within the window drops out of the plan and is never offered.
  An offer that fails to reach the orch stays pending, so the next tick retries it with no new wait.
- **One offer per tick.**
  Every offer due at one tick goes out as one `draft-offer` item whose line holds one line per draft.
  An offer of one draft still names its slug in the `[autonomy] draft-offer <slug>:` line; an offer of several names none.
  The board is read again as the item is mailed, and a unit naming a task no longer in draft is left out of it.
- `dispatch` is split so the forward-writing and mailing half, `send`, takes a fixed instruction.
  The batched offer uses the orch instruction, since the plan already offered each unit only where the release-draft row gives the orch the release at that unit's own level.
- The draft-offer kind stencil now tells the orch that an offer lists one line per draft, each taken on its own.

## Design decisions

- The window is measured by fingerprint changes the module itself observes, not by the board's `revised` stamp,
  so it depends on no other machine's clock and survives a module restart through the relay record.
- The window is a package constant rather than a config key: nothing asks to tune it per hub.
- The other kinds the module handles were checked for the same pattern and left as they are.
  `report` is already one mail per `beam.report_batch_min`;
  `run-watch` posts one line per change of a run's watched state, which is the content the orch needs at once;
  `intake` posts one line per intake conclusion.
  None repeats one item per write the way draft offers did.

## Tests

`TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull` now drives the module across the window:
a write on a draft within it delays only that draft,
the drafts due together arrive as one offer naming no slug,
a lone due draft arrives as an offer naming its slug,
and a changed draft is offered again only after a fresh window.
`TestModule_MailsTheOrchNothingForAReleasedDraftOrAnAgentWaitingOnItsAnswer` starts its offers' wait one window back,
so the release during planning still lands on the tick that would mail.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy

# Shared-shortname refusals name the operator's step and why no verb can

When two hubs on one machine read the same shortname, every lookup of that shortname is refused.
The refusal named both paths but gave only "remove the extra clone" as its way forward.
It did not say who removes it or how, or that nothing in `lym` can.
A session that met it, for example a hub-wide config write from a sandbox run, had nothing to act on.

## What changes

- `hubregistry` gains `SharedShortnameWayForward` and `SharedShortnameRefusal`, the one text for this refusal.
  It names the clashing hub paths and says the operator keeps the hub in use and deletes or moves each other hub's directory from a shell outside any lym session.
  It also says why: no lym verb removes a hub or changes a recorded shortname, and a hub whose directory is gone stops counting at once.
  `Records.Lookup` uses it, and so does the creel stand-in in `testkit/creelfake`, so the two cannot drift apart.
- `sandboxhub.RunMayWrite`, for a hub whose shortname the machine record holds at another path, names both paths.
  Its way forward is to write the recorded hub instead.
  To keep the unrecorded one instead, the operator deletes or moves the recorded hub's directory and runs `lym creel inbox` in the kept hub once, which records it.
- The sandbox judge no longer appends its own way forward to a machine-record refusal (`hubregistry.ErrUnresolved`).
  Before, a clash in the caller's or target's shortname got a second, wrong step after the record's own: "fix that hub's config file" or "name a hub this machine records".
- `lym peer link`'s refusal of a shared shortname now uses the shared text, and lists hub paths instead of prime worktree paths, since a hub directory is what gets removed.
- The Slack channel keeper's refusal and the hub view's "Two hubs of one shortname" page give the same step in their own words.
  Those packages do not import `hubregistry`.

## Design decisions

- No new verb, and nothing gains a way to delete a hub: the step stays the operator's, done by hand.
  The refusal says outright that no lym verb clears the clash, because none does.
  `lym fabric shortname` refuses to change a recorded shortname, and no verb removes a hub.
- The `viewcli` refusal for a hub whose prime worktree does not resolve still mentions an unused clone.
  It refuses something else, not a shared shortname, so it is unchanged.

## Tests

- `hubregistry`'s shared-shortname row now checks the whole refusal text, way forward included, against a literal.
- `TestRunMayWrite` checks each refusal's way forward instead of only that an error came back.
  That covers the new second-clone text and the record-lacks-hub text.
- The Slack keeper row checks for the new wording.

## Merge danger

**Door:** two-way
**Blast radius:** hubregistry

# Slack carries only lines that ask the operator to act

Under full autonomy the orch posted a line opening `[operator] released <slug>:` after every release,
and the Slack relay forwards every orch reply that opens `[operator]`,
so the operator's phone was notified for routine status.
Slack now carries only the lines that ask the operator to act: a knock-off relay, a held line, a split-ready and a merge-ready notice.

## Changes

- `contracts/orchrole/role-autonomy.md`: Releasing notes has the orch report `released <slug>:` in its pane only, never opening with `[operator]`.
  Reaching Slack names the four action lines as the only ones posted to `<shortname>:SLACK`,
  and keeps every other line, a released line and any other status line included, in the pane.
- `contracts/orchrole/role-triage.md`: the release step of a `full`-stamped triage line reports its released line the same way.
- `contracts/orchrole/role-slack.md`: under `halts` or `full`, a status line is not a reply meant for the operator, so it does not open with `[operator]`.
- `internal/creelengine/slackpost.go`: `ReleasedPhrase` leaves the kind phrases a Slack post's slug is read from,
  since no released line reaches the relay any more; its test row goes with it.

The relay's `[operator]` filter on turn replies is unchanged: it still forwards the action lines.

## Design decisions

- An answer to the operator's own Slack message still opens with `[operator]`, since role-slack's rule for replies meant for the operator stands; only status lines are taken out.
- The hub's own orch rules carry a section matching the old released-line rule.
  Removing it is a change to the hub's rules after this lands, not to this repository, so this change leaves it.

## Merge danger

**Door:** two-way
**Blast radius:** orch

# Slack carries only action lines; released lines stay in the pane

Under full autonomy the orch posted every release line to Slack, opening `[operator] released <slug>:`,
and the relay forwards every orch reply that opens `[operator]`.
The operator's phone received far more than it needed.
Slack now carries only what asks the operator to act: a knock-off, a held run, a split ready and a merge ready.

## What changes

- `contracts/orchrole/role-autonomy.md`: the release rule of Releasing notes reports the released line in the pane, opening `released <slug>:`.
  The line never opens with `[operator]`.
  Reaching Slack lists the four action lines as the only ones posted to `<shortname>:SLACK`,
  and says every status line, a released line included, stays in the pane.
- `contracts/orchrole/role-triage.md`: the full-autonomy triage step reports its released line the same way.
- `contracts/orchrole/role-slack.md`: while autonomy is `halts` or `full`, a status line is not meant for the operator and stays in the pane.
  This closes the gap where the rule to open every operator-bound reply with `[operator]` could be read to cover status lines.
- `internal/creelengine/slackpost.go`: `ReleasedPhrase` and its entry in `slackKindPhrases` are removed,
  so a post opening `[operator] released` no longer yields a slug.
  `TestOpeningSlug` drops its `Released` case.
  The relay's `[operator]` filter is unchanged for the action lines.

## Design decisions

- A status line is kept out of Slack by never opening it with `[operator]`, not by a new filter.
  The relay keeps forwarding every `[operator]` reply, so the orch's wording is the only gate.
- Removing the phrase from the slug list is consistent with that: no orch text produces a released post any more.

## To check by hand

- The `slackKindPhrases` literal in `internal/creelengine/slackpost.go` is now one long line;
  it was not reformatted, so check it against the repository's line-length and formatting rules.
- The loomyard hub's own orch rules still hold a section matching the old released-line behaviour,
  and it is to be removed after this lands; that change is not in this diff.

## Merge danger

**Door:** two-way
**Blast radius:** orch

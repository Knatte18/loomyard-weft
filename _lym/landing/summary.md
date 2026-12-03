# report: add `lym report digest`, a summary of hub events by entry

`lym report digest [--since <time|duration>] [--format json|markdown]` summarizes a span of the hub's event record beside the board,
so an operator returning to a hub reads one short summary instead of a time-ordered log.
It is read-only and runs from the prime worktree only.
`--since` takes an RFC 3339 time or a positive duration back from now, and defaults to `12h`.

Events are grouped by entry.
Each group shows what landed, what halted, what was chosen and why, and what waits for the operator;
other events are only counted.
An entry with a run on the board also shows its state and row, even with no event in the span.
Events that concern no entry, such as config changes, form their own group.
When the span opens before the record's earliest event, or the record is empty, the output says so.

## Design decisions

- `internal/hubevents` gains kind names for runs, landings, halts, intakes, triage, settled stops, config changes and Slack posts.
  This change adds no writer for them.
  Until one writes these kinds, the digest has no landings, halts or operator waits to show from them.
  A separate change that adds writers of these kinds is expected to add the same const block, byte for byte,
  so that either can merge first.
- A wait comes from a `slack-post` event whose text opens `[operator]` followed by `severe halt`, `held`, `merge ready` or `split ready`, then the slug.
  It is listed while that entry is on the board and not done, so a halt resolved on an entry that is still open keeps showing.
  Only the latest post of each kind per entry is kept.
- `internal/slackengine` now declares the operator marker and those phrases, and `slackcli` and `dobbyengine` use its constants.
  The posted text is unchanged.
- For such a post the slug is read from the text, with a trailing colon dropped, rather than from the event's recorded entry.
- A rename links an entry's older events to its new slug only through the rename recorded in a board write's text,
  read by the new `boardengine.RenameInWriteText`.
  Handles do not link them, because a removed entry's handle is given out again.
- A board at the tip that does not parse is an error, not an empty board.

## To check by hand

No run of the verb against a live hub's event record is part of this change; the engine is tested on fixtures.

- A renamed entry's events splitting into two groups, in `ComputeDigest` and `slugsAfterRenames`
  (`internal/reportengine/digest.go`).
  The code follows a recorded rename, and `TestComputeDigest` covers events under the old slug joining the new one's group;
  check the same on a real record that holds a rename.
- A waiting post's slug keeping its trailing colon, in `operatorWait` and `slugsAfterRenames` (same file).
  The code reads the slug from the post's text and drops the colon, and `TestComputeDigest` covers a `held` post;
  check that a post from a real writer joins its entry's group.
- Once writers for the new kinds are present, check that a `slack-post` event's text starts with the post itself,
  since a wait is recognized only at the start of the text.

## Merge danger

**Door:** two-way
**Blast radius:** report

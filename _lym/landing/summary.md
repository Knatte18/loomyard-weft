# Recognise Claude Code's newer API-error retry prompt

After an API error ends a turn, recent Claude Code releases leave `Send a message to try again` in the input box,
where older ones left `Resend your message to try again`.
`claudeengine` knew only the older wording, so it read the newer prompt as a draft someone typed:
a revive refused the pane with `the input box holds a draft` and left the run stopped until someone cleared the box by hand.

`holdsOnlyAPIErrorPrompt` in `internal/shuttleengine/claudeengine/session.go` now matches a box holding exactly either wording,
wrapped over lines or not.
`IdleSession` reads such a box as idle and `InputBoxText` as empty, so a revive clears and resends with no one at the pane.

## Design decisions

- The wordings are one list, `apiErrorRetryPrompts`, so a later wording is one more entry.
  The older wording stays, since sessions on older Claude Code releases still show it.
- The match stays exact over the box's words: a draft that only opens with either prompt still reads as a draft.
- The cases are new rows in the existing `TestIdleSession` and `TestInputBoxText` tables.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle

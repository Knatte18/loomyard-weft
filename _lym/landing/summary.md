# Recognise Claude Code's new API-error retry prompt

After an API error ends a turn, Claude Code now leaves `Send a message to try again` in its input box.
The Claude engine knew only `Resend your message to try again`, so it read the new text as a draft someone had typed.
`lym tender revive` then refused the strand and left the run stopped until someone cleared the input box by hand.

Both wordings now count as Claude Code's own retry prompt, so an input box holding only either one reads as empty.
This applies to the idle-session check and the input-box text read alike.
A draft that holds more than the prompt is still reported as a draft.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle

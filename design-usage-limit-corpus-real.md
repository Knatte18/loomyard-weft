# Replace the rebuilt usage-limit corpus with a recorded turn end

`usage-limit-corpus-real` · Note · enhancement, claude

## Seen (2026-12-03)

`usage-limit-recording` landed its usage-limit turn-end corpus with hook lines rebuilt by hand:
`internal/shuttleengine/claudeengine/testdata/corpus/usage-limit-turn-end/events.jsonl` carries `events_reconstructed: true`.
Its landing summary calls this a departure from `PATTERN-test-stand-ins`,
since no session had recorded a real usage-limited turn end when it ran.

## Idea

The next time a Claude session hits a usage limit, keep its hook lines and transcript.
Compare them with the rebuilt corpus, replace the rebuilt lines with the recorded ones,
and drop `events_reconstructed`.

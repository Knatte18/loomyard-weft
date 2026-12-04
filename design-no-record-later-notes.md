# Agents file no notes asking to record a case later

`no-record-later-notes` · Task · enhancement, pattern, docs · running · Code-Burler-Review

## Seen (2026-12-04)

Agents keep filing notes that ask to replace a rebuilt or hand-made stand-in with a real recording "the next time" a live session shows the case,
such as the removed `usage-limit-corpus-real`, which waited for a Claude session to hit a usage limit by chance.
Such a note waits on luck, and the recording it asks for goes stale with the next version of the outside thing.
The operator does not want these notes (2026-12-04).

## Decision

- `PATTERN-test-stand-ins` states that a stand-in rebuilt because no real recording was at hand stays as it is, marked as rebuilt with its source.
  Its kind's `tier3` contract test, which can record it again from a live session, is what replaces it; no note asks for a recording later.
- The stencils and skills that tell agents to file follow-up notes (writers, fixers, Friction-Reflect, the board tidy agent, landing summaries) say:
  never file a note whose work is to record a case from a live session, or to replace a rebuilt stand-in with a recording.
- Find every place an agent is told to file notes and add the rule where agents read it; keep it stated once and referenced elsewhere.

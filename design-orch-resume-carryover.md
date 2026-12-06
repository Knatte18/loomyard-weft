# A resumed orch gets every old operator instruction carried over again

`orch-resume-carryover` · Note · bug, shuttle, orch

## Seen (orch, 2026-12-06)

- The operator asked the orch to restart itself and continue its session.
  The orch ran `lym orch stop` then `lym beam start` from a detached process; the start relaunched it with `prompt_source: resume`, same session id.
- The resume prompt carried over 199 "operator instructions" under "the session this one replaces ended before it finished".
  They were every message the operator had typed into that session over two days, all already handled;
  the resumed session still holds them in its context.
  The shuttle log said `operator instructions carried over into a re-spawned run ... instructions=199`.
- On a resume of the same session the carry-over adds only tokens and a risk that the session acts on old instructions again.

## Idea

- When the relaunch resumes the same session, carry over no operator instructions; the session already has them.
- When it starts a fresh session, carry over only instructions typed after the last orch note or since the last turn that ended, never the whole history.

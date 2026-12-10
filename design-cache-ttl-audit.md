# Find every one-hour or switched prompt-cache lifetime that costs without need

`cache-ttl-audit` · Task · research, shuttle, claude · starting · Worktree-Create

## Question (operator, 2026-12-10)

A one-hour prompt cache costs more to write than a five-minute one, and a request asking for one lifetime never reads an entry written at the other.
Find every place a lym session or fork asks for one hour where it does not need it,
and every place a session switches lifetime midway, so it writes its context again.

The operator's view, to test: only interactive sessions, such as the orchs, need one hour; every run role and fork needs five minutes.
An agent that waits on something slow, such as a gate, keeps its five-minute cache warm through lym's shuttle wait verb instead,
so a long wait is no reason for one hour: check that every such wait goes through it.

## Scope

- Every launch path that sets a cache lifetime, such as `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` and each role's main-conversation lifetime:
  which roles and forks ask for which lifetime, and why.
- The transcripts of 2026-12-03 to 2026-12-09 in the three config directories' `projects/`:
  each request's `promptCacheRequested` and its one-hour and five-minute writes,
  counting sessions that switch lifetime and the writes the switch causes,
  and one-hour writes in roles whose gaps between turns stay under five minutes.
  Reuse `docs/research/tokens/fork-cache-miss-2026-12-09/forkcache.py` where it fits.
- Price each finding at the API list price over that week, as the spend study did.

Records and code only: no runs, no sessions started, no code or config changed.

## Report

`docs/research/tokens/` gets the report: each place found, its cost over the week, and the change that removes it.

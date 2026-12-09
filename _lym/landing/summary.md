# Study why the first fork of a fan misses its parent's cache

Adds `docs/research/tokens/fork-cache-miss-2026-12-09/report.md`, with the script `forkcache.py` beside it, and lists it in `docs/research/README.md`.
No code or config changes.

The 2026-12-02 spend study found that the first-spawned fork of each fan rewrites the parent's whole context, about 10% of a week's spend.
This study finds the cause in the Claude Code transcripts:

- Since `eb8ad64c5` (2026-11-27) every launch line sets `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL=1h`, while every run role's main conversation asks for `5m`.
  A one-hour request does not read a five-minute cache entry, so the first fork reads only the system prompt and tool prefix and writes the rest at one hour;
  later forks read that one-hour entry.
- Before the switch, 0 of 1,123 first forks missed; after it, 1,507 of 1,590 did.
  Forks on five minutes started the same way, while the parent still streamed its Agent calls, and read the parent's context, so streaming is not the cause.
- Fix: set the subagent lifetime to the role's resolved main-conversation lifetime.
  Over the study week that saves about $678, 12.1%: $559.97 of misses and $117.83 of one-hour premium on other subagent writes.
  Forks of five-minute roles lose the 180-second foreground exemption `eb8ad64c5` bought; the report lists the 15 subagent gate calls that would be affected.
  Moving main conversations to one hour instead would add about $914 a week and is rejected.

## Design decisions

- **The spike fans are left out.**
  The task asked for up to two spike fans of three forks to confirm the cause, and named no one to run them.
  The answer to that question was to leave them out, since the before/after switch over thousands of real fans settles the cause.
  This is an unrecorded parent correction until it is recorded on the task.
- **The fix is not made here.** It goes to a task of its own.

## Merge danger

**Door:** two-way
**Blast radius:** docs

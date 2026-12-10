# Study which prompt-cache lifetimes cost without need over one week

Adds `docs/research/tokens/cache-ttl-2026-12-10/report.md`,
the script that produces its figures, `ttlaudit.py`, and its entry in `docs/research/README.md`.
The study reads the Claude Code transcripts of 2026-12-03 to 2026-12-09 in the three config directories,
prices them at the API list price, and changes no code or config.

## Findings

- **Every main conversation asked for five minutes, the orch's included.**
  The template puts `orch` and `webster` on one hour and their launch lines set `CLAUDE_CODE_PROMPT_CACHE_TTL=1h`,
  but the user settings file the config directories share sets the variable to `5m` in its `env` block,
  which Claude Code takes over the launch line.
  The orch has asked for five minutes since 2026-11-07.
- **The orch loses on five minutes.**
  It rewrote its context 202 times after gaps of five minutes to an hour, waiting on mail or the operator: $80.91.
  One hour would cost $28.67 more on its other writes, a net saving of $52.23 a week.
- **Every other role is right on five minutes:**
  one hour would cost them $687.64 more in writes to save $41.74 of rewrites.
- **The forks' one-hour switch under five-minute parents cost $553.20 in the week**,
  $455.61 of first-fork misses and $97.59 of one-hour premium, against $1.38 of reads one hour kept.
  It is already fixed by `ae0bf43bf`: on 2026-12-10 no run-role fork asks for one hour and none misses.
  The orch's and `webster`'s subagents still ask for one hour under a five-minute main conversation, $3.84 in the week.
- **Gate calls keep their cache warm.**
  Two gate calls let a five-minute cache expire, $0.32.
  The run roles' other rewrites come from waits between turns, the re-prompt after the verify gate the largest at $12.77.

## Design decisions

- The recommended change brings the role's lifetime to the session through the `env` block of the per-launch settings file,
  which Claude Code ranks above the user settings;
  removing the entry from the operator's user settings is the alternative that needs no code.
  The study confirms the override from a live orch's environment against its transcript,
  and leaves the precedence of `--settings` to one launch in the change's own run.
- The first-fork miss rule and prices match `fork-cache-miss-2026-12-09/forkcache.py`'s cost mode,
  whose figures for the same window agree with this study's to the cent.
  `forkcache.py` runs its whole module on import, so the new script carries its own reader instead of importing it.

## Merge danger

**Door:** two-way
**Blast radius:** docs

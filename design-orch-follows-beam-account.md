# An orch session runs on the account lym picks for its prime or beam

`orch-follows-beam-account` · Note · bug, claude, orch, batten

## Seen (2026-12-02)

The prime's orch session ran with no `CLAUDE_CONFIG_DIR`, so it ran on the default `~/.claude` login,
while `lym claude account show` named the prime's row `auto`, running on account 2.
The orch had been relaunched from its stored launch line, which keeps the account it first launched under,
so the row's pick never reached the session.
The operator could move the orch to another account only by `/login` inside the session,
outside every lym mechanism, and an orch left on a nearly spent account stops following up the runs.

## Operator decision (2026-12-02)

An orch session, the prime's and a beam's, runs on an account through lym's own mechanism,
the same `CLAUDE_CONFIG_DIR` export every spawned session gets,
from the moment the beam starts.

## Idea

- Every orch launch, a refresh or distill relaunch included, resolves `beam.account` and exports its `CLAUDE_CONFIG_DIR`,
  instead of reusing the account in its stored launch line.
- `lym beam create` and the beam's first orch launch resolve the beam's account the same way.
- A verb moves a running orch to another account: it records the new account on the prime's or beam's row
  and relaunches the orch session on it, resuming its conversation.

# orch role: add the unattended autonomy level's rules

`beam.autonomy: unattended` already exists, but the orch role said nothing about it.
This adds its rules to `contracts/orchrole/role-autonomy.md` and names the terms in the glossary.
Only role texts, the glossary and a research note change; there is no Go change.

## Rules under `unattended`

- The orch never asks the operator.
  A scope change is filed as a board note and a cancel becomes a hold;
  a run that cannot finish within its decision record is severe.
- A design call or circling stop the arbiter hands on takes the narrower reading.
  Agent questions are answered, not relayed, except one showing the run cannot finish.
- The orch never accepts a round with an open BLOCKING finding or a red gate, nor one handed on over an unreadable input.
  The same applies to a Finalize halt after its fix reviews ran out of rounds.
  Such a run is held with `lym tender pause <slug> --hold`.
- A relayed severe halt also holds its run.
  An owner halt is the exception when the pause refuses a run another machine owns.
- A defect or hub config stop the orch settles is also filed with `lym selfreport create`.

## Rules for both autonomy levels

The orch relays every severe halt itself, one whose notice reads `settle: operator` included,
and keys the relay with the notice's `halt:` value.
The text no longer says lym classifies no halt.

## Design decisions

- No Go code posts a `settle: operator` halt to Slack or chases an unsettled stall.
  Rules telling the orch to leave those to such posts would lose severe halts,
  so the role has the orch relay them all.
  The relay-only-what-the-orch-classifies rule, the in-pane relay while the slack button is off
  and leaving a halt with no settling action to a later post are not written.
  `docs/research/orch-unattended-rules.md` lists what is missing and which rules change once it is built.
- `orch-role.md` gets only short pointers where its own rules would ask the operator or accept a round.
- The glossary lines for unattended autonomy and the settlement table are new, and the severe halt line is rewritten.

## Merge danger

**Door:** two-way
**Blast radius:** orch

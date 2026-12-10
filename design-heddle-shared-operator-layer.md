# Ship the general orch rules in lym and drop the per-machine heddle layer

`heddle-shared-operator-layer` · Note · enhancement, heddle

## What was seen

The loomyard hub's repository heddle entry `orch-rules` holds rules that are not about this repository:
how the orch talks to the operator, settles stops and keeps the board.
Other hubs never get them, since a repository entry reaches only its own hub.
Heddle's per-machine operator layer, `heddle.json` in the per-user lym config directory, is empty,
and the operator wants no rules kept per machine.

## Decision (operator, 2026-12-10)

These rules are general: ship them in lym, in the shipped heddle layer with target `orch-prompt`, worded for any operator.

- Keep Haiku workers under 100k context.
- A note is planned or deleted, never left idle.
- Name an entry to the operator by its handle and slug with what it does, never by a translation of its slug or title.
- Name menus, settings and buttons by their English names, even in a reply in another language.
- Write every file in English, docs and reference files included, whatever language the chat is in.
- When the operator says a run is stuck, or says just fix it, at a stop that waits for them, that is the go-ahead:
  settle it at once with the recommended option.
- At a review escalation whose open findings only ask for narrower tests or a purer test seam, prefer accept over another round:
  few broad tests, never every corner covered one by one.

The rule against "kort" and "logg" is left out: the shipped glossary already rules both words out.

Remove the per-machine operator layer from heddle, its reading of `heddle.json` and the verbs' operator layer choice,
since no rules are kept per machine.

After this lands, the orch removes these rules from the loomyard hub's `orch-rules` with `lym heddle set`,
leaving only `update-plugins.sh`, pushing `main` and the sandbox hubs.

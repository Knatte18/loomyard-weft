## Goal

```markdown
## What was seen

The loomyard hub's repository heddle entry `orch-rules` holds rules that are not about this repository:
how the orch talks to the operator, settles stops and keeps the board.
Other hubs never get them, since a repository entry reaches only its own hub.
Heddle's per-machine operator layer, `heddle.json` in the per-user lym config directory, is empty,
and the operator wants no rules kept per machine.

## Decision (operator, 2026-12-10)

These rules are general: ship them in lym, in the shipped heddle layer with target `orch-prompt`, worded for any operator.
Every rule shipped is one short line, per `scribe:prose`: no background, no examples, no restating (operator, 2026-12-10).
Where lym's shipped text already says the same, drop the rule rather than add it twice.

- Keep Haiku workers under 100k context.
- A note is planned or deleted, never left idle.
- Name an entry by handle, slug and what it does.
- Name menus, settings and buttons in English.
- Write every file in English.
- "Stuck" or "just fix it" at a stop is a go-ahead: settle it with the recommended option.
- At a review escalation over narrower tests only, accept.

Rules a board sync on 2026-12-09 dropped from the loomyard hub's heddle, which neither lym's orch role nor its board policy carries:

- Never run a test, trial or python yourself.
- A task body works without hub config.
- A trivial change, such as a config flip, takes `speed`.
- The orch note holds only current state; lasting rules go in heddle.

Ship one more entry in the shipped layer with target `agents-file`, so every agent on every machine gets it,
not only the orch (operator, 2026-12-10). The operator wants it as one line, worded close to this:

- A quote is word for word, typos included; give other wording as a paraphrase, without quotation marks.

The rule against "kort" and "logg" is left out: the shipped glossary already rules both words out.

Remove the per-machine operator layer from heddle, its reading of `heddle.json` and the verbs' operator layer choice,
since no rules are kept per machine.

After this lands, the orch removes these rules from the loomyard hub's `orch-rules` with `lym heddle set`,
leaving only `update-plugins.sh`, pushing `main` and the sandbox hubs.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-10): Haiku bound ships as worded

Decision: Ship 'Keep Haiku workers under 100k context' as the operator worded it, with a Pattern-Departure trailer naming the operator decision of 2026-12-10. The drops of rules lym's shipped text already says stand.

Rationale: The operator ruled the Haiku bound a general rule and gave its wording; no lym command shows it. board-policy and orch-role on main now carry the dropped rules, added after the entry body was written.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

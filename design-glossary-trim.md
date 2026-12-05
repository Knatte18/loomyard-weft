# Shorten the glossary every orch prompt carries

`glossary-trim` · Note · enhancement, heddle, docs

## Seen (operator, 2026-12-05)

The glossary, `internal/heddleengine/glossary.md`, has grown long, and the shipped heddle entry `lym-glossary` puts all of it into every orch prompt.
Several lines run to three or four clauses, such as parked run, full autonomy and halts,
and some terms rarely come up in the orch's talk with the operator, such as pusher, support log and triage cadence.

## Idea

Shorten every line to its one defining clause and its banned words, leaving the details to the docs that own them.
Keep the glossary to the terms an agent and the operator use; move the rest to the reference docs.
Aim at about half its present size, keeping the rule that a used word a line rules out is named.

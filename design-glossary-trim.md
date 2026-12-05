# The orch prompt carries a short core glossary; the full glossary is read on demand

`glossary-trim` · Task · enhancement, heddle, docs · running · Code-Burler-Review

## Seen (operator, 2026-12-05)

The glossary, `internal/heddleengine/glossary.md`, has grown long, and the shipped heddle entry `lym-glossary` puts all of it into every orch prompt.
Several lines run to three or four clauses, such as parked run, full autonomy and halts,
and many terms come up only now and then, such as pusher, support log and triage cadence.

## Decision (operator, 2026-12-05)

The overview is important and stays whole, but most of it is needed only on demand.

## Idea

- Split the glossary in two: a short core that the orch prompt carries, and the full glossary read on demand.
- The core holds the terms the orch uses with the operator in most turns, such as board, entry, task, note, project, run, recipe,
  decision record, Sketch and autonomy, each as one defining clause with its banned words.
- The full glossary stays one file, with every term, and is reached on demand:
  the core says where it is and when to read it, such as before naming a term the core lacks.
- The rule that a word a line rules out is named, and that a new term is added to the glossary, stays in the core.

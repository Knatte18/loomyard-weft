# Autonomy module executors: ruling-note prune, tidy removals, note bundling and release, held rounds

`autonomy-executors` · Task · feature, dobby, arbiter, docs, stencil, orch

Decision record: [Sketch](decision-autonomy-executors.md)

Depends on: [`autonomy-core`](design-autonomy-core.md), [`arbiter-rulings-off-board`](design-arbiter-rulings-off-board.md)

Filed from the Sketch `autonomy-module`.

Takes: autonomy-core's module, dispatch and D4 mail. Builds D6 whole (the ruling-note-prune row, the dobby state record's list of counted landings to prune and clearDoneRuns clearing a run only once its landing is counted, the module's prune and duplicate removal), D7 whole (the tidy-remove-note row and the tidy stencil's removal at full), D8 whole (the four row flips and texts, the triage-agent-darn text, triage.go's darn-from-triage checks flipped to lym, the module's bundling sweep line to the triage agent with its skip list, the triage stencil's motif drafts, and the module's release with its mechanical depends_on and project rule), D9 whole (the upkeep fragment files a dead-code note as enhancement) and D10 whole (the held-round-hold row, the hold through lym tender pause --hold, the [operator] held line to SLACK). From D5 it builds one clause: the release reads a draft's status again before it writes and drops a release the board refuses. It rewords role-autonomy.md's Releasing notes pass and escalation lines so the orch does not repeat what the module now does; the file itself goes in autonomy-orch-prompt.
Delivers: At full, lym prunes landed and duplicate ruling notes, the tidy agent removes done notes itself, notes become released draft tasks without the orch, and a held round is held by lym, never flipped.
Exports: the dobby state record's prune list (read by the module's prune, in this part); stopclass rows ruling-note-prune, tidy-remove-note and held-round-hold (asked by the module and by dobbyengine's tidy start, in this part); the triage agent's sweep line (sent by the module, in this part)

The part changes these packages:

- internal/autonomyengine (about 900 changed lines)
- internal/dobbyengine (about 300 changed lines)
- internal/beamcli (about 120 changed lines)
- internal/stopclass (about 80 changed lines)
- docs (about 15 changed lines)
- contracts/stencils/beam (about 120 changed lines)
- contracts/orchrole (about 40 changed lines)

## Operator decision (2026-12-06)

Arbiter rulings no longer reach the board: `arbiter-rulings-off-board` keeps them on the run.
So this part builds none of D6's ruling-note prune: no ruling-note-prune row, no prune list of counted landings for ruling notes and no duplicate removal of them.

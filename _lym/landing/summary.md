# Study one week of Claude spend by hub, row, role, model and cache

Adds a research report, `docs/research/tokens/spend-2026-12-02/report.md`, on where the Claude usage of 2026-12-02 to 2026-12-08 went.
`lym report cost` gives per-run means by recipe and profile, which does not say which hubs, roles, rows, models and kinds of turn take the spend.
No code or config changes.

The report prices every assistant message on this machine, across every hub and all three config directories, at the API list price.
A subscription bills no dollars, so each figure is an API-price equivalent that ranks usage.
It covers:

- spend per hub, hub orch, hub agent and fork;
- spend per run row and role;
- spend per model and effort, and the ceiling saving of moving each role one model step down;
- cache reads, writes and fresh input per row, forks that miss the inherited cache, and re-writes after idle gaps;
- the ten dearest sessions and what made each dear;
- fixed overhead per run session, and spend before the writer's first edit;
- a ranked list of the five changes that would save the most, each with its estimated share.

`spend.py` beside the report produces every table but the hand-sampled fork fan: `python3 -I spend.py`, with `--from` and `--to` for another window.
`docs/research/README.md` gains an index entry for the report, with outcome `open`.

Closes nothing; no issue covers this study.

## Findings the report states

- The week comes to $5,594.76, 93.1% of it inside runs.
- Code-Review is the largest row at 43.7%, and the writer is next at 33.5%.
- Cache writes are 43.2% of the dollars from 5.9% of the prompt tokens.
- One fork in each fan misses the parent's cache, at $562.78, 10.1% of the week.
- Per-session setup text and its re-reads cost $730.91, 13.1%.
- The top-ranked change is the Code-Review fixer on Haiku, a 12.0% ceiling that no bench has tested.

## Design decisions

- Fable 5.2 has no row in `internal/shuttleengine/claudeengine/pricing.go`, so the script prices it as Fable 5.1.
  $60.11 of the week rests on that assumption, and the report says so.
- A message counts once per message id, under the transcript that first carried it, main transcripts before forks.
  Without this a fork's first line, which repeats its parent's spawning message, would be priced twice.
- Cache writes are priced at their own lifetime, five-minute or one-hour, because the one-hour writes appear only in fork transcripts.
- The model-step-down savings are ceilings that assume the same tokens and the same work.
  The report states that nothing in it tests this.
- The study is one pass over the window and started no agent session.

## To check by hand

- The fork-miss cause is not established.
  The report ties the first fork's miss to the parent's message still streaming its later Agent calls,
  but its hand-read sample covers one fan and the one-hour-write difference is untested.
- The run-start filter in the fixed-overhead section of `spend.py` (`start.date() < lo`) never excludes a run,
  because `first_seen` only holds messages inside the window.
  The report's wording, "whose first message falls in the window (the script reads only transcripts modified since the day before it)",
  matches what the code does: the transcript-modification cutoff is what limits the 409-run figure.
  A run that began before 2026-12-02 in a transcript modified inside that cutoff is still counted.
- Check the compaction figures of 56, 19, 6, 4 and 3 in the "Idle gaps, context cycles and restarts" section against a rerun of `spend.py`.
  The script keeps only compactions dated in the window and counts each once, though a session copied into two config directories carries it twice.
- The report's `lym report cost --since 2026-12-02` table runs a day past the sweep's window, so it does not tie out to the sweep.
  The report says this beside the table.

## Merge danger

**Door:** two-way
**Blast radius:** docs

# Darn writers hand a red gate to the fixer far more often, and no fixer outcome is kept

`darn-red-gate-rate` · Note · enhancement, loom, gate, report

## Seen (2026-12-02)

Measured from Claude Code transcripts of 258 darn runs since 2026-11-25 (scripts and tables in `.scratch/fixer-wait/`):

| | since 2026-11-25 | baseline 2026-11-08 |
|---|---|---|
| darn runs that needed a gate fixer | 78% | 50% |
| median fixer episode | 515 s | 409 s |
| p90 fixer episode | 1,162 s | - |
| episodes over 10 min | 45% | - |
| episodes handed back to the writer | 23% | 34% |

The baseline is `docs/research/loom/darn-writer-anatomy-2026-11-08/report.md`.
Darn fixers cost about $72 in the period, about $0.34 an episode and 8% of the darn writer's cost.
10 episodes ran into the 30-minute `fixer_timeout_min`.

lym keeps none of this durably:

- Gate run records in `_bolt/.lym/gate/runs/` hold nothing about the fixer.
- The fixer's records (`records.json`, `report-N.md`, `reply-N.md` under `<weft>/.lym/shed/<slug>/gatefix/Darn-Write-*/verify/`) are deleted with the worktree and are not in the archive tags.
- A fixer's outcome, done or handed back, and why it stopped are recorded nowhere, so a hand-back had to be inferred from the writer's next prompt.

## Idea

- Find why the darn writer hands a red gate to the fixer far more often than on 2026-11-08,
  such as the writer skipping its own gate before handing over, or tests that changed.
- Keep each fixer episode's start, end, outcome and reason in the gate run record or the archived run records,
  so `lym gate report` and `lym report` can show fixer time and hand-backs without the transcripts.

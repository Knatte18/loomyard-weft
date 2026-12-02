# Keep each gate fixer episode's start, end, outcome and reason durably

`fixer-outcome-record` · Task · enhancement, gate, report · draft

Depends on: [`budget-package-check`](design-budget-package-check.md), [`config-version-skew`](design-config-version-skew.md)

## Seen (2026-12-02)

Measuring darn's gate fixer since 2026-11-25 had to go through Claude Code transcripts, because lym keeps nothing of it durably:

- Gate run records in `_bolt/.lym/gate/runs/` hold nothing about the fixer.
- The fixer's records (`records.json`, `report-N.md`, `reply-N.md` under `<weft>/.lym/shed/<slug>/gatefix/Darn-Write-*/verify/`) are deleted with the worktree and are not in the archive tags.
- A fixer's outcome, done or handed back, and why it stopped are recorded nowhere, so a hand-back had to be inferred from the writer's next prompt.
- 10 episodes ran into the 30-minute `fixer_timeout_min`, which is also visible only in transcripts.

## Idea

Keep each fixer episode's start, end, outcome and reason in the gate run record or the archived run records,
so `lym gate report` and `lym report` can show fixer time, hand-backs and timeouts per run and over a period.

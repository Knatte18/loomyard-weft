---
round: 1
focus:
  - "docs/research/tokens/spend-2026-12-02/spend.py: does each report table's figure come from a code path that prices tokens per model correctly (input, cache read, cache write, output), and does the window filter cover exactly 2026-12-02 to 2026-12-08 across every account's projects directory?"
  - "docs/research/tokens/spend-2026-12-02/report.md sections 1 to 7: do the shares add up to the stated totals, and do the attribution of sessions to hubs, runs, rows and roles match what spend.py computes, with outside-run kinds (orch, dobby-spawned, forks) named as the board entry asks?"
  - "docs/research/tokens/spend-2026-12-02/report.md section 4 'One model step down': is the saving estimate derived from the price table and the measured tokens, with the cache and quality assumptions stated?"
  - "docs/research/tokens/spend-2026-12-02/report.md section 8: are there exactly the five ranked changes the board entry asks for, each with an estimated share that traces to a table earlier in the report?"
  - "Scope against the board entry: the report states that prices are an API-list-price equivalent, the diff changes no code outside the study's own directory, and every study question in the entry (hub share, row and role, model and effort, cache, ten dearest sessions, fixed overhead before first code edit) has a section."
  - "Claims and figures in report.md and the commit message: does each before/after or 'saves X' claim carry the figures it rests on, and does the command that produced a figure reach the path it describes rather than a cached record?"
  - "docs/research/README.md: does the new index entry follow the format of its neighbours, and is its 'Outcome: open' wording true of the diff?"
  - "Names of the tooling: do report.md, spend.py comments and the README entry name the tooling that wrote the change in a way the rubric flags, as opposed to naming lym as the report's own subject?"
  - "_lym/landing/summary.md: does its Merge danger section hold a one-word Door and Blast radius, and do its claims match the diff?"
---

Round 1 focus: the diff is one research report, its generating script and an index line, so the review centres on whether the numbers are correct and traceable.
The decision record's board entry is the measuring stick; its other sections are empty.

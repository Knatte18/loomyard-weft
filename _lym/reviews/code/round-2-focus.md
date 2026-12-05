---
round: 2
focus:
  - "In docs/research/platform/landlock-cost-2026-12.md, check that each claim in the findings section matches the figures in the Results table: the new-binary first-run rows, the git step rows (init, clone, add, commit, push), and the stat and mkdir/rmdir rows. Settle whether any finding says a restricted run shows no cost where the table has it slower than every plain run."
  - "In docs/research/platform/landlock-cost-2026-12.md and _lym/landing/summary.md, check that the per-operation cost and its scaling claims (per lookup, per file count) follow from the table's plain and restricted figures, and that the report and the summary's Findings on Neve agree with each other."
  - "In docs/research/platform/landlock-cost-2026-12.md near its opening, check that the source cited for the per-start figure on OSL-1046 holds that figure."
  - "In tools/machinecost/main.go, check that the package doc's list of what the probe creates and leaves matches what the -landlock path leaves behind, including temp roots."
  - "In _lym/landing/summary.md, check that the claim about where the marketplace check runs matches areacli's writeInitialAreaFile and initialAreaFile as the diff leaves them."
---

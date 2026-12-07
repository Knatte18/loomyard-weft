---
round: 2
focus:
  - "In docs/research/reed/typing-lag/report.md (Verdict and the 'Pane output' bullet) and the Findings bullets of _lym/landing/summary.md: does each rate and read count name what was counted? The server's /proc io counters include reaped children's reads, so check whether any of them is still presented as pane output."
  - "In the same Verdict and Findings text: is each statement about the cause of the operator's lag worded at the strength the study measured? Settle which parts are measured and which inferred, including the shared-scope explanation for lag-free plain tmux, and whether the proposed fix reads consistently with that."
  - "Across report.md and _lym/landing/summary.md: do the echo byte counts, the repeat and measurement counts, the busy cases' output rate against the live server's, the cgroup level that holds the CPU share and the scope of what reed_mouse_off measures agree with each other and with the study's test in typinglag_linux_test.go?"
---

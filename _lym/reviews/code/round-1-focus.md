---
round: 1
focus:
  - "docs/research/tmux-control-mode-probe.md, 'Timed tmux reads, from the code': check the table and the per-read process counts against the cited code and config defaults. Is any timed tmux call missing, or any interval, back-off or per-minute figure wrong?"
  - "probe_linux_test.go, statusRead, nameRepairRead and readsDueAt: do the argv, formats, order and schedule match what lym runs, so that the polling arm stands for 'polled as lym polls'?"
  - "probe_linux_test.go, both arms: are client CPU, server CPU and bytes read measured over comparable spans and quantities, and does the control client read 'the same events' the polling arm reads?"
  - "Report 'Measurement', 'Verdict' and 'Cheaper levers', and _lym/landing/summary.md: does each figure and conclusion follow from the measured runs or the code, including per-hub and per-minute extrapolations from a one-session setup?"
  - "Report 'What control mode would replace' and 'What a graphical front end would need': check the claims about tmux control-mode behaviour for correctness, and whether 'a control-mode client per hub server' is answered."
  - "Report 'psmux': check the claims against psmux's documentation and source at the cited commit, if reachable."
---

The change is a research report with its study test, so the weight lies on whether the report's claims hold against the code and the measurement.
The measuring window is 50 s where the entry asks for 60 s; weigh that departure against the entry and the reason the report and change description give.

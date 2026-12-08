---
round: 1
focus:
  - "docs/research/dotnet-clr-crash-cause.md, Occurrences: recount the crashes from the table rows and from the logs. Do the total, the farm/Neve split, the 20:17 two-crash row and the per-day table agree with each other and with the summary and the research index?"
  - "Same report, rate figures: do the numerator and denominator of '22 crashes against 165 runs' cover the same tests and the same unit (crash, test run, tier run)? Do 'one in seven or eight' and the 0.5 probability follow from them?"
  - "Same report, candidate cause: check each factual claim against the code and the crash reports in the gate logs (farm HOME and network namespace, the crash-report frames and threads, the files and symbols named for the change). Is each inference, including the sentinel access-time reading, stated no more strongly than its evidence allows?"
  - "Same report, 'What changed around 2026-12-06': verify the cited commits and dates. Does the history of that window hold a change to the environment a gate or farm run hands dotnet that the table misses or misdescribes?"
  - "Coverage of the task in the decision record: does the report give every occurrence from both gate logs and run logs, with time, test, host, crashed command, stack, memory limits and load, or say why one is unavailable? Do the reproduction runs stay within the caps and match the added decision on how the direct builds run?"
---

Seed focus for a diff that is a study report and its index entry; the review rests on whether its figures and claims hold.

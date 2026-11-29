---
round: 1
focus:
  - "internal/shuttleengine/deadline.go, `watchDeadline` with `sendWithin`: in which session states can the line be typed (busy, turn end held on background shells, dialog or question open, interactive, verify gate or gate fixer running), and does each leave the session with the turn the board entry wants it to have?"
  - "internal/shuttleengine/wait.go, the tick order and early exits of `Wait`: is `watchDeadline` reached on every path where a run can sit until its deadline, and what can a send that blocks or half-lands do to the loop's other checks and to later typed input?"
  - "Deadline movement and reattach: do `run.covered`, a pause or machine sleep that moves `run.deadline`, and the `deadlineWatch` reset on each `Wait` give correct warnings, including no repeated parent notice and a correct time left?"
  - "Parent notice and typed line wording against what the code does: the limit named (`run.spec.Timeout`), the time left, and the advice to raise `darn.writer_timeout_min` before a resume. Does a resumed `Darn-Write` step read the raised value, and does the entry's request that the limit can be raised hold?"
  - "Which other `Darn-Write` sessions or entry points run under `darn.writer_timeout_min` (restart, reattach, gate re-prompt, gate fixer), and does each one that should carry the warning carry it?"
  - "internal/shuttleengine/doc.go and internal/darnengine/doc.go: read each paragraph the diff inserts into as a whole. Do the neighbouring sentences still say what they referred to, and does any stated rule about notices and typing into a pane agree with the new behaviour?"
  - "The new darn.yaml key `writer_timeout_notice_min`: behaviour of an existing config that lacks it or that another binary reads, and whether the repository's docs and constraints for a new config key are met. Also check the change description's door and blast radius calls against this."
  - "internal/shuttleengine/deadline_test.go: which behaviours the diff adds, such as the retry spacing, the stop at the deadline and the deferral under a pause, have no test, and does each existing row check what its name says?"
---

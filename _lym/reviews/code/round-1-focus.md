---
round: 1
focus:
  - "internal/testkit/tmuxrec/testdata/*.json: source.command changed in the diff while date and recorded content did not. Settle whether pattern/PATTERN-test-stand-ins.md's rules on what a recording names as its source and on hand-written content allow this, and whether the change description's account of it holds."
  - "recordCommand in recordings_realtmux_test.go: check against internal/gatecli's host routing that the command as written keeps the run, including any fallback or rerun, on the caller's machine and parses with the test arguments after `--`. Settle whether any other place in the repository documents a record command for these tmux recordings that the diff left without it."
  - "tmuxrec.Save in tmuxrec.go: settle whether the raw machinename.Hostname is the right name for the host a run executed on, compared with the machine name the gate and farm report and the rules in pattern/PATTERN-owner-machine.md, and whether the hostname-read failure path keeps the write cause."
  - "internal/testkit/tmuxrec/save_test.go: the test pins the whole error string, including the operating system's wording. Settle which platforms its tier0 run covers and whether it holds on each, and whether the test meets the rubric's test-economy dimension."
  - "Commits of the range: settle whether the Root-Cause trailer names the defect or defects the diff's fix removes, given that the record command and the save error change in separate commits."
  - "New and changed comments (the package doc in tmuxrec.go, the Save doc comment, the recordCommand comment) and _lym/landing/summary.md: check each claim against the code, including the statements about the gate, about the old error text, about other callers of Save, and the Merge danger door and blast radius."
---

Seed focus for round 1, drawn from the range's diff, commit messages and change description.
The diff is small: the record command, the host in a failed save's error, one new test and the recordings' source lines.

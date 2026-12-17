---
round: 1
focus:
  - "internal/tenting/writeprobe.go, `beneath` and `walk`: find keeps traversing while earlier batches have modes changed. Settle whether an entry's -perm sorting or a directory's traversal can see another batch's temporary mode (e.g. two hard-linked names of one read-only file, as local git clones make), and whether that can change a verdict or leave a mode altered compared with the old per-entry script."
  - "internal/tenting/writeprobe.go, `walk`: compare the batched chmod u+/u- with the old per-entry change and restore. Cover a chmod that fails for some or all of a batch (the restore now runs regardless), the early break on the first writable entry, each of the four find groups (w, wx, x, none) and their order, and argument-length limits of the chmod call."
  - "Mode left behind on an interrupted check: the added bit can now remain on a whole batch rather than one path. Settle whether checkTimeout or a kill makes this worse in practice, and whether every comment and doc that describes the restore guarantee says what the script now does."
  - "Root cause and the answer key's Expected line: the record asks that the check's time not grow with the number of loose objects, or that the start window not count it. Settle whether the change meets this, what per-entry cost remains for thousands of entries, and whether the commit messages' and comments' claims about processes and time are supported."
  - "internal/tenting/probe_test.go, TestConfinement_CheckStartsNoProcessPerReadOnlyEntry: settle whether it pins what it says. It uses read-only directories and counts only chmod and ls, while the reported case is read-only files. Check it would fail on the old script and whether any test covers verdicts and restored modes for batched files and for the wx and x groups."
  - "internal/tenting/probe_test.go: the makeDeepDir extraction and header rewrite. Settle whether TestConfinement_CheckProbesWrites still checks what it did before."
  - "The move of probeScript from tenting.go to writeprobe.go: settle that the moved text differs only where the commit says, and that no doc or comment elsewhere still points at the old place or old per-entry behaviour."
---

Seed pass for round 1. The decision record holds only the goal (issue #479); its Scope, Decisions and Constraints sections are empty, so the goal's Expected line is the main yardstick.

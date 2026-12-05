---
round: 1
focus:
  - "internal/areacli/area_test.go `detachFromPane`: does the pane's wait loop (`while [ ! -e .left ]; do sleep 0.05; done`) have any bound, and what does a test see when the setsid script never starts: a hang until the package timeout, or a clear failure?"
  - "`detachFromPane`: does `touch .left` run only after `setsid` has taken effect, so the pane can no longer hang up the child? Check that `sh script` under `setsid` is the process that touches the mark, and that `setsid` forking when it leads a process group does not leave the script in the pane's session."
  - "`detachFromPane` call sites (dobby, reboot script, detached fill, survivor script): does each caller keep its old command, quoting and redirects (the `> /dev/null 2>&1` now sits only on the setsid shell), and does `exec command` change any output or exit-status behavior the subtest reads?"
  - "The `detached` counter and the `probe` directory: is the stem unique per rig (`second` versus `rig`, `r.hub.Path`), and does the probe directory exist when `writeFile` runs for the dobby and creel callers?"
  - "Root cause against the commit's `Root-Cause:` trailer and the decision record's no-test-seam entry: does the diff remove the setsid race for every `setsid ... &` pane start in `area_test.go`, or does any call site in the file or in the package still start a detached process the old way?"
---

Round 1 focus: the diff is one test-file change, so the questions are about the helper's correctness and coverage of every call site.

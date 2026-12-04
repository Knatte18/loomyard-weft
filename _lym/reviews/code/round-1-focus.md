---
round: 1
focus:
  - "internal/testkit/lymbin/farm_linux.go: does StartRootFarm clean up fully on every failure path (newuidmap/newgidmap errors, start-script failure, test end), leaving no stray process, mount or temp file?"
  - "internal/testkit/lymbin/farm_linux.go: does the start script's tmpfs over /srv and /var/lib, plus the bound /etc/passwd, stay inside the user namespace so it never touches the host's real paths?"
  - "internal/gatecli/farmdotnetrootmode_integration_linux_test.go: is the skip for no subuid range and for a hard core limit below 1 keyed on the limit itself, with a stated cause, and does the test still fail on the umask-077 fault when it runs?"
  - "internal/gatecli: the non-root umask test must stay as it was; did the diff change or loosen any assertion of it?"
  - "internal/farmserve and internal/lymdirs: do the moved run-user and dpkg-status constants leave no stale reference, and does farmserve behave as before?"
  - "PATTERN.md and pattern/PATTERN-test-isolation.md: does the os/exec exemption widen to newuidmap and newgidmap only, with the declared wording?"
  - "Commit messages: does any claim need a Pattern-Departure, Loosened-Check or Root-Cause trailer the range lacks, and does any repository doc or comment name the tooling that wrote the change?"
  - "Scope: does the diff leave LimitCoreDumps and the gate prelude untouched, as the parent's decision requires?"
---

Focus is set from the decision record's Goal and the parent's added decision, and from the diff stat and commit messages of the range.

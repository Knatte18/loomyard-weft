---
round: 2
focus:
  - "internal/testkit/tmuxrec/save_test.go: the tier0 test of `Save` writing into a missing directory. Settle whether any assertion still depends on an operating system's wording of the write cause, such as `no such file or directory`, so that it would fail on Windows, where `tmuxkit.Main` runs this package's tests. The behavior to guard is the host prefix `tmuxrec: write recording on host <host>: ` and a wrapped cause."
---

The test must pass on every platform the package's tests run on.

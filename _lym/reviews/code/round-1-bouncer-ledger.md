---
round: 1
ledger:
  - key: nice-does-not-cross-cgroups
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: priority-test-cannot-fail
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: prebuild-and-golist-normal-priority
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: build-shell-priority-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: windows-priority-class-untested
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.

- `nice-does-not-cross-cgroups` (F1): the lowered nice value only divides CPU inside the gate's own cgroup, so interactive programs in sibling cgroups gain nothing; the claims in the doc comments and change description rest on it.
- `priority-test-cannot-fail` (F2): under the gate the test inherits the values it asserts, and outside it the shell can read its nice value before it is set.
- `prebuild-and-golist-normal-priority` (F3): the prebuild's `go build` and `expandPackages`' `go list` run at normal priority.
- `build-shell-priority-untested` (F4): no test fails if the build step stops using the lowered-priority shell.
- `windows-priority-class-untested` (F5): no test reads the Windows shell's priority class.

---
round: 1
ledger:
  - key: extra-language-deps-deadline-no-fallback
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: dependency-run-no-waitdelay
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: fetch-client-timeout-missing
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
---

Round 1 (first round, no prior ledger) raised three MEDIUM findings.

- extra-language-deps-deadline-no-fallback (F1): in `runFarmAttempt`'s extraGroups loop (`internal/gatecli/farmattempt.go` ~546), a dependency deadline error is logged as "this machine cannot send them" and skipped, so the run goes to the farm without later groups instead of falling back as the doc comment and `farmdoc.go` promise. The fix mirrors the run's own-language deadline check and adds a test row; mechanical.
- dependency-run-no-waitdelay (F2): `DependencySource.run` (`internal/farmlisten/dependencies.go` ~483) sets no `WaitDelay`, so a grandchild holding the stdout/stderr pipes keeps `cmd.Output` blocked past the deadline. The fix sets a bounded `WaitDelay`; mechanical.
- fetch-client-timeout-missing (F3): the decision record asks for a fetch client with a timeout as well as a deadline; the diff leaves `DependencySource.Client` nil. The fix either builds a client with a transport header timeout or defers to the parent for a ruling, a choice still open, so it is marked design-wrong.

The review rejected concerns about broken-tree-store cleanup, join/leave pairing, the Lstat/OpenInRoot race and results-buffer sizing.

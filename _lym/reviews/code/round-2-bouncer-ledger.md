---
round: 2
ledger:
    - key: junit-build-failure-closed-as-farm-fault
      rounds: [1]
      status: resolved
    - key: shortage-marker-hides-package-build-failure
      rounds: [1]
      status: resolved
    - key: cache-fault-pattern-misses-cgo1-files
      rounds: [1]
      status: resolved
    - key: no-verdict-then-pressure-stop-judged-as-code
      rounds: [1]
      status: resolved
    - key: halt-of-other-kind-drops-unjudged-line
      rounds: [1]
      status: resolved
    - key: failed-cache-drop-skips-and-is-reported-done
      rounds: [1]
      status: resolved
    - key: early-peer-check-skips-guard-steps
      rounds: [1]
      status: resolved
    - key: timed-host-rule-names-host-local
      rounds: [1, 2]
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: budget-rerun-docs-lack-pinned-exception
      rounds: [1]
      status: resolved
    - key: local-rerun-wording-in-language-guides
      rounds: [1]
      status: resolved
    - key: webster-verify-help-omits-farm-fault
      rounds: [1]
      status: resolved
    - key: unjudged-cause-lists-incomplete
      rounds: [1]
      status: resolved
    - key: tmux-tier-refusal-reason-stale
      rounds: [1]
      status: resolved
    - key: free-space-floor-guide-misstated
      rounds: [1]
      status: resolved
    - key: door-called-two-way-over-wire-field
      rounds: [1]
      status: resolved
---
Round 1 put its weight on the rule that decides whether a failed farm run is a farm fault or a judged code failure, then on the Go build-cache fault detection and drop, with a few smaller cases and stale texts.

Round 2 reports all of these resolved except the timed-host spec. `contracts/specs/gate-timed-host-spec.md:17` still sends a whole timing comparison to `--host local` when the farm cannot run one side. The arbiter has ruled the replacement in scope, so the open author decision of round 1 is settled and what remains is a fixed sentence change (LOW, scope).

The round 2 review also notes, as no blocking defect, that the JUnit and vstest counters set no `build` mark, so a build failure beside a shortage marker in both the attempt and its rerun still reads as a farm fault there. It is not filed as a finding.

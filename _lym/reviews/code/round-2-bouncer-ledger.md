---
round: 2
ledger:
  - key: orch-full-autonomy-release-skips-no-parked-entry
    rounds: [1]
    status: resolved
  - key: front-task-escapes-parked-project
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: replay-parked-field-row-untested
    rounds: [1]
    status: resolved
  - key: summary-overstates-release-refusal-reach
    rounds: [1]
    status: resolved
  - key: board-skill-omits-park
    rounds: [1]
    status: resolved
  - key: dobbytasks-park-wiring-untested
    rounds: [1]
    status: resolved
---
Round 1 raised the orch contract's missing parked skip under full auto, a front-task exemption from a project's park,
two missing test pins and two prose corrections.
Round 2 reports all of them resolved except the front-task exemption.
The parent has since ruled that one in scope, and `Parks.Of` in `internal/boardengine/park.go` is unchanged.
Round 2 files it again as its only finding, and its class here is relabelled from `scope` to `design`.
Its fix removes an exemption that code, docs and tests state, and changes what the front-task filer meets
under a parked project, so the result needs a fresh review.

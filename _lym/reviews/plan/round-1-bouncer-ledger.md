---
round: 1
ledger:
  - key: card8-start-branch-after-reed-calls
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: card8-go-arm-sent-to-llm-driver
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: card10-refuses-broker-covered-verbs
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: card1-retry-resends-started-request
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: card8-stepstoprunner-in-process-in-tent
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: card7-webster-fresh-flag-dropped
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: card2-attach-ignores-finished-run
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: card11-note-misses-unrouted-reed-builders
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: card8-tentedstep-maps-all-to-until-stop
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: creelcli-cli-go-file-length-cap
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: docs-overview-second-shuttle-verb-list
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

First round. Two BLOCKING findings both concern card 8's tented `lym loom start` branch: it sits too late in the call chain and ignores the driver arm. Card 1's retry semantic is a gating design finding. Two decision-class findings (card 10's refusal set, card 2's finished-run attach) need the parent's choice. The rest are local corrections to cards 7, 8, 11 and file placement in creelcli.

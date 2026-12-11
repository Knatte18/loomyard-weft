---
round: 3
ledger:
    - key: card8-start-branch-after-reed-calls
      rounds:
        - 1
      status: resolved
    - key: card8-go-arm-sent-to-llm-driver
      rounds:
        - 1
      status: resolved
    - key: card10-refuses-broker-covered-verbs
      rounds:
        - 1
      status: resolved
    - key: card1-retry-resends-started-request
      rounds:
        - 1
      status: resolved
    - key: card8-stepstoprunner-in-process-in-tent
      rounds:
        - 1
      status: resolved
    - key: card7-webster-fresh-flag-dropped
      rounds:
        - 1
      status: resolved
    - key: card2-attach-ignores-finished-run
      rounds:
        - 1
      status: resolved
    - key: card11-note-misses-unrouted-reed-builders
      rounds:
        - 1
      status: resolved
    - key: card8-tentedstep-maps-all-to-until-stop
      rounds:
        - 1
      status: resolved
    - key: creelcli-cli-go-file-length-cap
      rounds:
        - 1
      status: resolved
    - key: docs-overview-second-shuttle-verb-list
      rounds:
        - 1
      status: resolved
    - key: card3-misses-landed-runner-start-and-list
      rounds:
        - 3
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: card7-webster-answer-decoded-as-untagged-runresult
      rounds:
        - 3
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: card8-live-driver-answered-as-joined
      rounds:
        - 3
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: card8-tented-arbiter-refiles-deferred-note
      rounds:
        - 3
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised 11 findings, resolved in round 2, which found nothing. Round 3 reviewed an amendment and raised four BLOCKING scope findings: card 3 misses the landed runner's start and list sites, card 7 decodes the webster answer into a type with no JSON tags, and card 8 treats a live driver as refused when the runner answers it as joined and would file the arbiter's deferred note twice. Each fix is local and fixed by the finding text.

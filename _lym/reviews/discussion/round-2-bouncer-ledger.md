---
round: 2
ledger:
    - key: drift-defer-refused-by-child-caller-check
      rounds:
        - 1
      status: resolved
    - key: slug-unbounded-caller-text-escapes-hub
      rounds:
        - 1
      status: resolved
    - key: detached-driver-inherits-caller-strand-name
      rounds:
        - 1
      status: resolved
    - key: dash-payload-parsed-as-flag
      rounds:
        - 1
      status: resolved
    - key: guard-category-keys-writable-unbounded
      rounds:
        - 1
      status: resolved
    - key: os-root-escape-fact-misstated
      rounds:
        - 1
      status: resolved
    - key: lym-root-exposes-unstated-state-files
      rounds:
        - 1
      status: resolved
    - key: child-env-names-caller-hub-claim-false
      rounds:
        - 1
      status: resolved
    - key: untented-admission-differs-from-host
      rounds:
        - 1
      status: resolved
    - key: records-root-opened-by-replaceable-name
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: config-admission-misses-machine-crosspair-parent-keys
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: config-env-marker-leaks-daemon-environment
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: argv-slug-in-rows-whose-verb-takes-none
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: board-queue-refused-for-task-strands
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised nine findings, all fixed as asked; the round-2 review marks F1 to F9 resolved.
Round 2 found five new BLOCKING design defects, each on text the round-1 fixes changed.
Two let a tented caller read host secrets: a records root opened by a replaceable name (F10), and `${env:` expansion in config values (F12).
One lets a tented caller run a command outside its tent through `desktop.window_command`, a Machine key (F11).
Two leave admitted rows that cannot work: the slug in the argv of `loom resume`, `drift status` and `loom status` (F13), and `board queue`, which `MoveInQueue` refuses for every task strand (F14).

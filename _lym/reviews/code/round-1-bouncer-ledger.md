---
round: 1
ledger:
    - key: partial-goroot-send-kept-as-complete
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: storego-never-replaces-version-without-go-binary
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: apt-get-simulate-install-contract-unbuilt
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: go-stream-symlink-refusal-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: findgo-refusals-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: waiting-lease-refusal-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: no-floor-check-after-install
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: provision-sent-to-other-protocol-farm
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: cancelled-apt-get-reported-as-exit
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: staging-directories-survive-killed-server
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: waiting-leases-lose-arrival-order
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: hello-provisioning-fields-pinned-only-empty
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: apt-update-other-failure-paths-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: beginprovision-refusals-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: gateslot-doc-lacks-farm-packages
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: gatecli-doc-misses-down-reason-and-provisioning
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: dpkg-contract-comment-overstates-recording
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: callergo-parse-untested
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so nothing recurs.

The gating findings concern the Go distribution path, where a failed send can be kept as a whole version and then never replaced,
and farm-side refusals that no test reaches.
The `apt-get -s install` half of the contract test waits on a recording or a ruling from the run's parent.
The rest are smaller provisioning behaviours, test gaps and doc omissions.

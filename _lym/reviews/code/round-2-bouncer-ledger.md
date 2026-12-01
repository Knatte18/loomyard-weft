---
round: 2
ledger:
  - key: partial-goroot-send-kept-as-complete
    rounds: [1]
    status: resolved
  - key: storego-never-replaces-version-without-go-binary
    rounds: [1]
    status: resolved
  - key: apt-get-simulate-install-contract-unbuilt
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: go-stream-symlink-refusal-untested
    rounds: [1]
    status: resolved
  - key: findgo-refusals-untested
    rounds: [1]
    status: resolved
  - key: waiting-lease-refusal-untested
    rounds: [1]
    status: resolved
  - key: no-floor-check-after-install
    rounds: [1]
    status: resolved
  - key: provision-sent-to-other-protocol-farm
    rounds: [1]
    status: resolved
  - key: cancelled-apt-get-reported-as-exit
    rounds: [1]
    status: resolved
  - key: staging-directories-survive-killed-server
    rounds: [1]
    status: resolved
  - key: waiting-leases-lose-arrival-order
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: hello-provisioning-fields-pinned-only-empty
    rounds: [1]
    status: resolved
  - key: apt-update-other-failure-paths-untested
    rounds: [1]
    status: resolved
  - key: beginprovision-refusals-untested
    rounds: [1]
    status: resolved
  - key: gateslot-doc-lacks-farm-packages
    rounds: [1]
    status: resolved
  - key: gatecli-doc-misses-down-reason-and-provisioning
    rounds: [1]
    status: resolved
  - key: dpkg-contract-comment-overstates-recording
    rounds: [1]
    status: resolved
  - key: callergo-parse-untested
    rounds: [1]
    status: resolved
---
Round 1 raised a blocking defect on the Go distribution path, test gaps on farm-side refusals, smaller provisioning behaviours and doc omissions.
Round 2 resolves all of these but two.

The `apt-get -s install` contract stays open and gates.
It was a `decision` finding in round 1, was ruled in scope, and is now a `design` finding:
the `simulate-missing` recording is committed, but the review found no test reading it,
and the change description still said no such answer was recorded.

The arrival order of waiting leases is narrowed but open:
a lease arriving between the provisioned signal and the drain of the waiting list can pass earlier ones.
Two resolved keys, the waiting-lease refusal test and the other `apt-get update` failure paths,
were fixed differently from the proposal, and the round 2 review accepted both rebuttals.

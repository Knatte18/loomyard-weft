---
round: 1
entries:
  - key: package-entry-carry-names-no-run
    status: closed
    finding: F1
    reason: "6b8e3449b: covered returns the matching package entries and subtract's len(remainder) == 0 branch appends runsCovering(parts, listed) to reusedFrom; the subtract test row asserts the named run"
  - key: bare-reuse-config-key-in-gatecli-comments
    status: closed
    finding: F2
    reason: "6b8e3449b: the greenRun.noReuse field comment and the openGreen doc comment in internal/gatecli/green.go name gate.gates.<key>.reuse in full"
---

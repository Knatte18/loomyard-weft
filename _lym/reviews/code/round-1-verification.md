---
round: 1
entries:
  - key: running-fallback-claims-no-agent
    status: closed
    finding: F1
    reason: "52a4d94d2 and 03b9d8fe2 make the fallback `running <row>, no wait recorded` (checklist.go:44,828), claiming nothing about an agent, and update the help text, doc comment, test expectations and summary, which now lists the hook's waits including held"
---

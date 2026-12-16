---
round: 2
focus:
  - "internal/driftcli/amend.go (callerBy, checkParentCaller) and internal/driftcli/doc.go: does `drift defer` admit a caller that sandboxhub.RunMayWrite permits, while `drift amend` keeps its old check, with no import cycle?"
  - "internal/sandboxcli/cli.go Command Long text: is every config key named in it rendered from named constants through configengine's key-name helper, per PATTERN-config-key-names?"
  - "internal/sandboxhub/records.go printRecord: can a FIFO or other non-regular file under a records root block the open, or is it refused before the open?"
  - "internal/sandboxhub/judge.go readFacts: do read rows (records, loom resume) check that the target hub's recorded path holds the target's Bolt shortname, as RunMayWrite does?"
---

Round 2 re-checks the round 1 corrections for correctness only.

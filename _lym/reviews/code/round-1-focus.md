---
round: 1
focus:
  - "internal/areaengine/inside.go: does AreaJudge give the same answer as the former Proc.IsAreaHub in every branch, including unreadable /proc, a failed scan (is the error cached, retried or swallowed), and which way each failure judges the hub?"
  - "internal/hubregistry/hubregistry.go: does any judge outlive one pass, or is one pass's reading reused for a decision that needs a fresh one, such as a write after waiting on a lock?"
  - "internal/hubregistry and its callers (creel Lookup, Find, Live, record writes): does any path in one operation still ask for a new check per hub, or per record read, so that whole-machine scans still multiply?"
  - "The board entry asks to find the loop that reads every process's cgroup and cut the reads: are there other repeated callers of ScopeHoldsProcess, processesIn or IsAreaHub, in daemon polling loops especially, that still account for the reads?"
  - "internal/shuttleengine/claudeengine/machineusage.go: is the Area mark from Live equal to the former per-hub judgement for every entry Live can return, both inside and outside an area?"
  - "Change description and commit messages: check the claims about reduced scans (at most one per pass, stale entries as the multiplier, no before/after counts) against the rubric's bullets on claims of improvement and measurement, and the two-way door and blast radius against what a wrong judgement can break."
---
Seed focus for round 1; no findings have been judged.

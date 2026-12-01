---
round: 1
focus:
  - "internal/farmserve/trim.go and scheduler.go: does the trim remove least recently used files, skip a binary in use, stop under three quarters of the bound, and hold new grants until active runs end, as D13 says?"
  - "internal/farmserve/scheduler.go and ramroot.go: when the RAM root's free space is under 4096 MB, does the server trim first and answer busy only while still short (D10)? Does the queue report carry the hold?"
  - "internal/farmserve/modules.go and internal/farmwire/module.go: does the server accept module files only under cache/download, with path validation that rejects traversal, empty names and absolute paths? Does it report missing modules correctly?"
  - "internal/farmlisten/modules.go and internal/gatecli/farmchoice.go, farmattempt.go: does the caller send only modules named in go.sum that the farm lacks, run go mod download first for those its own cache lacks, and run the tier locally when one still cannot be sent (D17)? Are failure paths and spawns logged and waited on?"
  - "Runner environment (runner.go, runsession.go): are GOMODCACHE, GOPROXY as a file proxy at cache/download, GOSUMDB off and -mod=readonly set, with one shared GOCACHE in the RAM root?"
  - "Tests against the acceptance criteria: a tier0 test pins the trim's choice by last use, its target and the in-use skip; tier1 tests cover the grant waiting and trimming, a module sent, a module downloaded then sent, and a module that cannot be got running the tier locally. Check the new tests for tautology, duplication and loosened checks."
  - "Scope: the diff touches farmwire, cmd/lymfarm and the farmserve/farmlisten/gatecli packages; check each change is licensed by the record, and that paths and constants live only in internal/lymdirs."
---

Seed focus from the decision record's D10 and D13 and the diff's file list.

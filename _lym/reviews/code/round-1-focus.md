---
round: 1
focus:
  - "internal/areaengine/restrict_linux.go `closeInheritedDescriptors`: does closing while iterating a `/proc/self/fd` listing stay correct, including the listing's own descriptor, and does every caller of `Restrict` (launcher and attach client) tolerate losing a non-close-on-exec descriptor above stderr, such as one a caller means to keep?"
  - "Restrict's failure paths: a `/proc` read error or close error now aborts before no_new_privs; does any caller treat that as fatal where it should, and does `HostProcRoot` hold a valid path in the launcher's context?"
  - "Scope against the answer key: the amended entry drops the Go telemetry half and keeps the descriptor half, with the trials report recording trial 4. Does the diff set nothing for Go telemetry, and does the trials report and `docs/research/README.md` text match what the amended entry says?"
  - "Design statement: the entry asks to state the rule in the design. Check `internal/areaengine/doc.go` and `docs/overview.md` for accuracy against the code, including the claims about the launcher's and attach client's standard streams."
  - "Tests: the entry asks for a test that opens a writable file outside the allow list before the area starts and checks no process in the area can write through it. Check `internal/areacli/area_test.go` against that, including whether `ExtraFiles` placement really leaves the descriptor non-close-on-exec through the start chain, and whether the `restrict_linux_test.go` test duplicates the areacli test's coverage (test economy)."
  - "Commit trailers: the `Root-Cause:` trailer on 83b2608bf must name the defect the fix removes; the commit body's telemetry claim must match the trials report diff."
---

Seed focus for round 1, set from the decision record and the diff of the review range.

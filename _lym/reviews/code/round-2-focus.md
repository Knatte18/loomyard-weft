---
round: 2
focus:
  - "internal/fabriccore/boltrealign.go GatherRealignFacts and internal/fabricengine/boltrealign.go readBoltRealign: settle whether the number of git processes per pull or reconcile stays bounded when the head descends from no reflog value, and whether the chosen value is still the newest one the head holds."
  - "internal/fabricengine tests (broadreconcile_test.go, broadsync_test.go): settle whether some engine test drives a realign over a real repository, covering the base-handed replay read, the reflog read with push entries, and the move under the locks, and whether it fits the builder call cap."
  - "internal/fabricengine/originreconcilemoves.go readOriginEnded: settle whether the ended-set candidates for a realigned Bolt are computed from the head read in that function."
  - "internal/fabriccore/boltrealign.go GatherRealignFacts: settle whether the Twin and Folded chain reads happen only when RealignVerdict can read them, and whether the doc comment names the remaining cost."
---

Round 2 should read the diff `git diff a422ff0cf76342f4cfd67104ba89a98c3731888d..HEAD` fresh, with the usual dimensions.

---
round: 1
focus:
  - "internal/dobbyengine/cachetrim.go and the tick in internal/dobbyengine/loop.go: does the trim goroutine hold up under the dobby's end, re-exec or restart? Settle what ctx the trim gets, what buildcache.Trim does with a cancel, whether an in-flight trim is cut or left running, and what its lost outcome and recorded start mean."
  - "Due-time logic across countLandings (internal/dobbyengine/tidy.go) and trimBuildCache: does a landing batch lead to a trim as the board entry asks? Trace a landing counted while a trim is in flight, one counted in the same tick a trim starts, the first baseline pass, and every early return in tick that skips countLandings or the trim step, against the doc claim that it runs on every tick whatever else is held."
  - "internal/beamcli/dobbyprime.go over internal/buildcache and internal/gateslot: are the Report fields, the Skipped and error combinations and each scoper value handled correctly? Is the trim safe against builds running on the machine, including other hubs' prime dobbies trimming the same cache at once?"
  - "Farm cache: the board entry asks to check whether farmserve grows a Go cache the same way and to trim it there if so. Verify against internal/farmserve whether its existing bound and trim cover that growth, and whether the change description's claim about it holds."
  - "internal/dobbyengine/cachetrim_test.go against the rubric's test-economy and tests-check-what-they-say points: does it show a due trim running and a recent one skipped, does the harness's trim counting and channel replacement observe the real behaviour, and is any behaviour that guards data or run state left uncovered?"
  - "Documentation and claims: check the changed doc comments and docs (internal/dobbyengine/doc.go, internal/beamcli/doc.go, docs/overview.md, the dobbyprime.go header), any other document describing the dobby's steps, the state record or the build cache trim that the diff leaves stale, the repository's PATTERN rules, and each claim in _lym/landing/summary.md including its Merge danger door and blast radius (a new State field, and automatic deletion of cache entries)."
---

Seed focus for the first round, drawn from the board entry in the decision record and the diff of the review range.
The decision record's other sections are empty, so the entry under `## Goal` is the whole measuring stick.

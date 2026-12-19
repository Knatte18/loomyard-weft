```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens on the decision record: I attacked each claim and bound, and two break.

**Findings**

1. **MEDIUM — D9 / Acceptance criteria: there is no tier1 baseline to read "before" from.**
   - D9 takes "before from the package's tier1 baseline" out of `lym gate report`'s `package_costs`. Neither package has one.
   - `lym gate report` today:
     - `websterengine` tier1 has no baseline, only `latest.git_calls` 1936.
     - `webstercli` tier1 has no baseline, only `latest.git_calls` 2149.
     - The only baselines are at tier2: `websterengine` 1870 and `webstercli` 2322 git calls.
   - Under PATTERN-test-speed, a tier with no baseline is judged against the lowest tier covering it, so the tier2 figure becomes the reference.
   - That makes D9's "where a package's tier1 git calls rise" ambiguous. The engine's current tier1 latest (1936) already sits above its tier2 baseline (1870), so a cut could be read as a rise.
   - Fix: take "before" from a tier1 run's measured `latest.git_calls` on the merge base, which is what the plan-writer note asks for. Name the tier2 baseline as the figure a rise is judged against.
   - `webstercore` has no merge-base figure because the package is new. State its before as none.

2. **LOW — Constraints, `PATTERN-file-length`: the ratchet entry is incomplete.**
   - The record names only `recoverbatch.go` as above 1000 lines.
   - `cmd/lym/filelength_test.go` also lists `internal/websterengine/runlevel.go` at 1465, and the record does not mention it.
   - Rule moves out of `runlevel.go` must leave it at 1465 lines or fewer.

3. **LOW — D4 / D5: the rigs must sit in the external test packages.**
   - `internal/hubforge` imports `internal/websterengine` (from `go list -deps`). A `package websterengine` (in-package) test file therefore cannot import `hubforge`, because that would be an import cycle.
   - The engine has in-package test files today, such as `export_test.go`.
   - So `broadrig_test.go` and the flows must live in `websterengine_test`, as `gitfake_test.go` does. The record should say so.
   - `webstercli` is presumably fine, since its verbs fixture already uses `hubforge`.

**Claims attacked**
- Broken:
  - D9: the tier1 git-call baseline as the "before" figure (finding 1).
  - Constraints: only `recoverbatch.go` is over the length cap (finding 2).
- Held:
  - D1: a leaf core taking plain facts, importing the standard library only. Nothing in the moved families needs a non-stdlib type once the facts are copied out.
  - D2: verbs keep their order of reads. D1's "which read is due next" mechanism covers this, and I found no counterexample.
  - D3: the scope of "no hand-written `Git` implementation". `shedfake` embeds `MasterStarter`, `StrandStopper`, `AuditEngines` and `RefMatcher`, not `Git`. `envkit` stubs `WebsterRun`. Neither crosses the D3 criterion.
  - Scope / Constraints: the exported API `shedfake` and `envkit` use stays. They use `RunDeps`, `Geometry`, `RunOptions`, `RunResult` and the seam interfaces, and none of those are slated to move.
  - D4/D5: the rig's use of `hubforge` is possible, but only from the external package (finding 3).
  - D8: the cap counts call sites through `scankit.RequireFixtureBuilderCap`. A merged rig lowers the count, so post-cut measurement is coherent.
  - D10 and the PATTERN headroom: the overview has about 2,000 bytes of room for one line.
  - D6: the tier2/tier3 kept tests are unaffected.

**Tool calls**
1. Grepped `shedfake`/`envkit` for `websterengine.` and `cmd/lym/filelength_test.go`. My context lacked the kit uses and the ratchet list.
2. Ran `go list` on `hubforge`'s deps and the engine's imports. My context lacked the import-cycle facts.
3. Ran `lym gate report` keys. I needed the report shape.
4. Ran `lym gate report` `package_costs` for webster. My context lacked the baseline facts.
5. Summarized the baselines per tier. This confirmed there is no tier1 baseline.

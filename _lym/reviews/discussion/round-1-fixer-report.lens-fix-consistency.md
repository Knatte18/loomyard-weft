```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set for agreement with its sibling decisions, criteria and cross-references (fix-consistency lens).

1. **MEDIUM**: the D6 acceptance criterion contradicts the new serial-test rule in D6.
   - Changed text: D6's new paragraph, "goes in one serial test per family".
   - The criterion still reads "D6: the remaining tier1 tests are one broad test per family or hub shape". A family that keeps `t.Setenv` steps now holds a parallel broad test and a serial test, so a reviewer checking the criterion finds two tests for that family. The criterion needs to allow the serial test per family.
   - Evidence: decision-record.md, the D6 bullet in "Acceptance criteria", against D6's new paragraph on `t.Setenv`.

2. **LOW**: the support log still says D6's fold cuts no step.
   - Changed text: D6's "The fold cuts only the hub steps whose rules move to `internal/loomcore`…", the replacement for "The fold cuts no step".
   - support-log.md Turn 5 still reads "board-scope 3, D5 and D6 state no loss: fixed; … D6 says the fold cuts no step."
   - Evidence: support-log.md line 69.

3. **LOW**: the support log still counts two lost I/O failures.
   - Changed text: D4's accepted loss now loses only the queue directory that is a file. The failed entry removal became a step of the lone-landing flow.
   - support-log.md Turn 5 still reads "bound-breaker 1 … D4 names the rules D3 extracts and the two I/O failures lost outright."
   - Evidence: support-log.md line 49.

4. **LOW**: D7 still names only the queue hub's seed as the path the cache replaces.
   - Changed text: D7's narrowed rule, "Every tier1 and tier2 hub that needs stencils takes them from the per-binary cache", and its new criterion, "no tier1 or tier2 hub is seeded with stencils outside the per-binary cache".
   - Other tier1 and tier2 hubs seed their own stencils with `stencilkit.SeedInto`, and the narrowed criterion now covers them. The next sentence still says "the queue hub's per-hub `stencilkit.Seed` call is what this replaces", so a plan writer would miss the other seeds.
   - Evidence: the tier1 tests at `internal/loomcli/autonomy_integration_test.go:96`, `internal/loomcli/wiring_publish_integration_test.go:193` and `internal/loomcli/landlocally_integration_test.go:153`, and the tier2 test at `internal/loomcli/integration_driverbootstrap_test.go:157`.

I created no throwaway repositories.

Calls:
- Read `finalize_queue_integration_test.go:1120-1140`, the tier gates of the files that seed stencils, and the queue file's stencil seed. My context showed neither which queue test is serial nor the tiers of those files. The serial queue test is the flaky batch gate, which D4's accepted loss already drops, so it raised no finding.

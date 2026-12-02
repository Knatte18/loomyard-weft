```yaml
lens: board-scope
outcome: reported
```

Lens: board-scope. I checked the record against the board entry, its peers and the touching entries.

**Findings**

1. **MEDIUM (design), D2 / D3. The record assumes each package has one measurement per tier call, but the running peer `finalize-tier2-no-cache` may split that call.**
   - D2 says a package's measured time is the `Elapsed` of its closing `pass` event, covering every tier the call covers.
   - The peer's entry gives two options. One lets a covering tier use the cache for the covered tiers' tests. The other runs "the covered tiers with their own cache settings inside the covering tier's call".
   - Its changed paths are `internal/gatecli/tierrun.go`, `tiers.go` and `internal/gateslot/template.yaml`. Its decision record carries only the entry body, so it doesn't say which option it chose.
   - Under the second option, one Finalize call yields several `pass` events per package, some of them cached near 0. D2 and D3 would then judge only part of the package's time, or one command at a time. That under-counts against the operator's one-minute-per-package aim.
   - Fix: D2 should say how a package's time adds up when one gate call runs its tests in more than one command. Either sum the events per package per call, or judge per command and say so. Also add `finalize-tier2-no-cache` to `## Open risks` as the run whose landing sets that shape.

2. **LOW (scope), D1 / D5. The exemption is redefined, which is a defensible reading of the entry.**
   - The entry says a package over the budget is "listed as exempt" and its exemption is "dropped once a cutting task brings it under".
   - In the record, the exemption is a ceiling (D1). It is dropped by the orch after a notice (D5), not by the cutting run.
   - Both are reasoned departures, and the support log records them. Name the departure from the entry's wording once in D1's or D5's rationale, so review doesn't read it as a missed goal point.

3. **LOW (design), D4. A peer touches the same gate output.**
   - `gate-filter-report-fixes` (running, Darn-Write) changes how the gate "prints every finding".
   - D4 adds a new finding kind to that output.
   - This is no conflict today, but whichever run lands second must print the budget finding through the other's printer.
   - Name it in `## Open risks` or the notes for the plan writer.

**Goal points of the entry**
- 60 s budget per Go test package that the gate checks: met (D1, D2).
- A package over budget fails the gate, naming the package, its time and its slowest tests: met (D3, D4).
- A package already over is listed as exempt: met, as a ceiling (D1, D6). See finding 2.
- An exemption is dropped once a cut brings the package under: met through a notice and the orch's write (D5). See finding 2.
- How time is measured stably under load and slot sharing: met (D3).
- Farm host speed: settled as no scale, with the hosts named (auto-mode assumptions, D4).
- Where the budget and the exemptions live: met (D1).

**Entries, peers and parent commits checked**
- `cut-slow-test-packages` (peer): no conflict. It cuts `gatecli` and `loomcli` tests; D6 seeds from figures taken after it lands, and an open risk names it.
- `finalize-tier2-no-cache` (peer): conflict, finding 1.
- `gate-filter-report-fixes` (peer): overlap, finding 3.
- `chase-idle-gate-overrun` (peer): no conflict. Its "budget" is a gate call's wall time, and the record already keeps the key names apart.
- `farm-docs-glossary` (peer): no conflict. Its changes are docs and the glossary.
- `darn-asks-parent-deferred-428132` (peer): no conflict, no changed paths.
- `cold-fixer-changes-behaviour` (entry): no conflict. It changes what the cold fixer is told. D4 only keeps a failure made up solely of budget findings away from the fixer, which complements it.
- `farm-silence-and-parallel` (entry, Ready): no conflict. Farm hosts taking their own parallel settings changes the farm-measured time, which D3's two measurements and named hosts absorb.
- `gate-time-down` (project): no conflict, the record serves its aim.
- Parent commit `7b3a934` ("Drop merge-in from beam.pull_request"): no conflict, unrelated.

**Decision notes**
- No `Decision for test-package-time-budget:` note appears in `lym board list`, so there was none to read.

**Tool calls**
- `lym loom peers`: lists the peers and the parent commit; my context lacked them.
- `lym board get` of `cold-fixer-changes-behaviour` and `chase-idle-gate-overrun`: my context held only their titles.
- `ls` of the `finalize-tier2-no-cache` decision record plus its `## Decisions` span: to learn which cache option it chose. The span was empty.
- `grep` of that record for cover and cache terms: it holds only the entry body, so the shape is still open.

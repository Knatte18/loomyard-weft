```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state, and each acceptance criterion against the decisions it touches.

**Pairs checked**
- D1 × D4 (tables in internal test files, flows and rig in the external test package): held.
- D1 × D5 creelengine store tables (stay in the external package with the rig): held. Most creelengine test files are already `creelengine_test`.
- D2 × D6 (wording pins deleted only once a D2 row holds the words): held, but only for moved refusals. A refusal outside D3 keeps its pin.
- D2 (exported API unchanged) × D6 and the PATTERN-test-only-code constraint (a production helper only deleted tests used goes too): broken, finding 5.
- D3 tenting move × D9 holders × D5 (daemon tests stay): held. D9 lets a holder be renamed if its background line is repointed.
- D3 and D5 boardcli intake fold × D9 (`TestIntakeClose`, `TestIntakeImport_UnclosedIssueReportsShortResultAndClosePayload`): held through the repoint clause.
- D4 (external test package for flows) × D5 creelcli (`TestCreelCLI` and the broker smoke test kept "as today") × Scope Out (`tier3`): broken, finding 2.
- D4 (each hub step a site of its own) × D7 (the cap counts sites): held for `hubforge` and `gitkit` sites. Hub work through `boardkit` or `fabricengine` calls is not counted; I leave that to the bound-breaker lens.
- D5 boardengine (merge `boardtest`'s `TestSync` into the engine's sync flow) × D7 (a `boardtest` cap of its own): broken, finding 1.
- D5 creelcli (one shared hub) × D7 creelcli cap: held. One `CopyHub` site counts once.
- D6 bound × D8 map granularity × D5 (packages built of a few top-level tests with many subtests): broken, finding 3.
- D6 × D9 (named holders keep their name or are repointed): held.
- D7 × D8 (call sites against measured git calls): independent, held.
- D8 before figures × D1 production edits made before the first test edit: held. A rule move adds no tier1 git calls.
- D9 decision (repoint allowed) × D9 criterion (holder exists "under the name the background gives"): held if the background is edited in the same change.
- Constraint "tier0 spawns nothing" × D5 boardengine tier0 verb-family tests over a temp-dir board and the `Board` facade: held. `board_test.go` is tier0 today.
- D7 criterion ("each cap equals the count the change leaves") × D5 `boardtest`: broken, finding 1.

**Findings**

1. **BLOCKING · design · `_lym/discussion/decision-record.md` D7, with D5**
   - D5 merges `boardtest`'s `TestSync` into the engine's sync flow. That leaves `boardtest` with no fixture builder call site, so the `boardtest` cap test D7 asks for fails its own floor.
   - Evidence: the only builder call in `boardtest` is `hubforge.CopyHub` in `internal/boardengine/boardtest/sync_test.go:31`. `gitkit.HermeticGitEnv` in `testmain_test.go:18` is exempt.
   - `RequireFixtureBuilderCap` fails when the directory holds fewer than one builder call: `RequireFloor(t, total, 1, ...)` at `internal/testkit/scankit/buildercalls.go:89`.
   - Once the merge lands, the D7 criterion "each cap equals the count the change leaves" is 0 for `boardtest`, and the test cannot pass at that cap.
   - Fix: drop the `boardtest` cap, or keep the sync flow in `boardtest`.

2. **MEDIUM · design · `_lym/discussion/decision-record.md` D4, with D5 creelcli and Scope Out**
   - Every test file in `internal/creelcli` is in the internal package `creelcli`; it has no external test package. D4 still puts the package's flows and one rig in "its external test package".
   - That moves `TestCreelCLI`, the broker smoke test and its step files into a new `creelcli_test` package, with new `export_test.go` members for the unexported seams they use.
   - The smoke support (`smoke_helpers_test.go`) is shared with the `tier3` `smoke_llm_test.go`, which Scope puts out. Moving or rewriting that support changes tests the run cannot re-prove.
   - D5's "as today" for the creelcli steps does not match the move D4 forces.
   - Evidence: a package-clause count shows all 17 creelcli test files as `creelcli`. The tier3 file is `internal/creelcli/smoke_llm_test.go`.

3. **BLOCKING · design · `_lym/discussion/decision-record.md` D6 bound, with D8 and its D6 criterion**
   - The bound on deletion is D8's map, which names "the top-level tests it absorbed". The D6 criterion checks only "every deleted top-level test".
   - D5 keeps the big top-level tests and cuts subtests and rows inside them. A subtest or case dropped from a kept top-level test never shows in the map, so "a rule the map does not name keeps its test" does not bound those deletions.
   - Examples:
     - `TestCLI`, about forty steps: `internal/boardcli/cli_test.go:109`.
     - `TestCreelCLI`, about sixty subtests: `internal/creelcli/cli_test.go:471`.
     - `TestStore_Mail`, about a hundred cases: `internal/creelengine/verbs_test.go:146`.
     - The slackengine loops, already one top-level test per file, for example `holder_test.go`, `inbound_test.go` and `relay_test.go:324`.
   - Fix: the map and the D6 criterion name deleted subtests and cases, not only top-level tests.

4. **NIT · consistency · `_lym/discussion/decision-record.md` D2, with D6 and the Constraints**
   - D2 says the package's exported API does not change. D6 and the PATTERN-test-only-code constraint delete a production helper that only deleted tests used, and that helper may be exported.
   - Fix: D2 states the exception, as in "bar exported helpers only deleted tests used".
   - Evidence: the D2, D6 and Constraints text of `decision-record.md`.

Outside my lens: D5 claims a daemon, socket and journal directory per step keep the shared-hub creelcli steps apart. Steps that change hub-level state, such as "a hub whose shortname record is gone is not listed" at `internal/creelcli/cli_test.go:566`, are not pair-scoped. The existing-paths or bound-breaker lens should check them.

**Tool calls**
- One grep of where `boardtest`'s builder calls sit, and of the package clause of every test file in the five packages. My context had counts per package, not which file holds the `boardtest` call site or which test package each file belongs to.

I created no throwaway repositories.

```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked pairs of decisions that act on the same state or invariant in the decision record and support log.

**Findings**

1. **MEDIUM — D4 × D7: the single rig keeps the cap from noticing new hub steps.**
   - `scankit.RequireFixtureBuilderCap` counts call sites in source, not how often they run. Its source says a loop over one site counts once, and only direct `hubforge.`/`gitkit.` selector calls count.
   - D4 sends every builder through one rig file. A new flow that calls a rig helper, which itself calls `hubforge.CopyHub`, adds no call site, so the count does not move.
   - That defeats D7's stated purpose: "a cap keeps a new hub step for what needs a hub".
   - Fix: D7 states this bound. Either the rig exposes no wrapper and flows call `hubforge` directly, or the record accepts that the cap counts sites and not hub builds.
2. **MEDIUM — D2 × D6 (and the D2 criterion): nothing is left to show refusal wording survives.**
   - D2 says a moved rule "returns the same refusal with the same words".
   - D6 deletes tests that pin a message's wording, for example most of `TestStore_Mail`'s cases.
   - D5 keeps one refusal per family in the flows. D1's tables have literal expected values, but the record never says the rows assert the refusal text or way forward.
   - So a moved refusal whose words change passes every kept test. The D2 criterion ("kept flows pass unchanged in what they assert about refusals") cannot catch it.
   - Fix: say that D1 rows for a refusal assert its words and way forward, from literals. Wording pins are then deleted only where such a row holds them.
3. **MEDIUM — D5 × D6: creelengine's store tables.**
   - D5 says the store tables "keep one case per rule family that D3 did not move".
   - D6 says a case that broke before, or guards lost data or corrupt run state, keeps a row of its own.
   - `TestStore_Mail` and the deliver tables hold such cases: names reading as past findings, and the flaky `HookWake` case. D5's "one case" contradicts D6's keep rule.
   - Fix: D5 says "at least one case per family, plus D6's kept cases".
4. **LOW — D2 × D3 (boardcli run-settings, creelengine tenting).**
   - D2 requires the same reads in the same order.
   - D3 moves `refuseRunSettingsCaller` and the tenting judgement into functions "over facts". Both read the `*Board` or store lazily inside the refusal chain.
   - Collecting all facts up front changes the read order, and possibly the error a failed read gives.
   - The record does not say how facts are read lazily. loomcore's rule says the facts name which read is due next.
   - Fix: copy that clause into D2.
5. **LOW — D3 × D6 (slackengine bridge-in).**
   - D6 deletes slackengine's checks of "creel's body cap and mail retention" as re-checks of a lower package.
   - But the drop-at-cap and "answered, not posted" behaviour is slackengine's own decision in `bridgein.go`, and D3 lists no bridge-in family to hold it.
   - Fix: either add the bridge-in cap and retention decision to D3, or say that only the creel constant's value goes and slackengine's reaction keeps a row or flow case.
6. **LOW — D6 × D8 (map granularity).**
   - D8's map works per rule family. The D6 criterion asks that "every deleted test's rule appears in D8's map".
   - A family-level map cannot show that one specific deleted case's rule has a row, so D6's bound cannot be checked as written.
   - Fix: D8's map names, per family, the deleted tests it absorbs, or D6's criterion is stated per family.

**Pairs checked**
- D1 × D2 (in-package unexported rules vs unchanged exported API): held.
- D1 × D6 (unexported rules tested through `export_test.go` vs deleting unused `export_test.go` members): held, since the new members are used.
- D2 × D3 (read order vs facts-based moves): broken, finding 4.
- D2 × D6 (kept words vs deleted wording pins): broken, finding 2.
- D3 × D5 (moved families vs kept flows): held, except creelengine, finding 3.
- D3 × D6 (slack families vs deleting creel re-checks): broken, finding 5.
- D4 × Scope (rig vs kits unchanged; Slack stand-ins carried unchanged): held.
- D4 × D7 (one rig vs a cap that counts call sites): broken, finding 1.
- D5 × D6 (one case per family vs critical cases keep a row): broken, finding 3.
- D5 × D7 (kept tier1 flows vs cap set to the post-cut count): held.
- D5 boardengine `TestSync` merge × Scope (`boardtest` in scope; concurrency tests kept): held.
- D6 × D8 (deletion bound vs family map): weak, finding 6.
- D8 × Constraints and Open risks (merge-base figures vs today's readings and peer drift): held, both say the merge base's own figures are used.
- Constraint "no new stand-in" × D4 (slack rig carries existing fakes) and × D5 (flows use only fakes the replaced test used): held.
- Constraint baseline raise × D5 new flows: held.
- Acceptance criterion D7 × D4: the criterion "fails when builder calls exceed the cap" holds literally, but see finding 1.

**Tool calls**
- Read the first 60 lines of `internal/testkit/scankit/buildercalls.go`, to learn whether the cap counts call sites or calls. My context had only the function's name and the fabric test that uses it.

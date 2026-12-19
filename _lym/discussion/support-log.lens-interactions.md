```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state, then each acceptance criterion and constraint against the decisions it touches.

**Findings**

1. **MEDIUM — D1, D5 and D7 against the second acceptance criterion: no remaining test checks that refusal text is kept.**
   - D1 says a refusal or way forward that moves into the core "keeps its words".
   - The second acceptance criterion says no verb's refusal or way forward changes, as shown by "the kept flows and the existing CLI tests that stay".
   - D5 forbids flows from asserting "the text of a message". D7 deletes every test that pins "the wording of a message, refusal, way forward or template".
   - D1 makes the core's output "a refusal with its way forward". A `webstercore` row that asserts that output's text would itself be a wording pin under D7.
   - So the criterion claims something a test can check, but every check of it is deleted.
   - Fix: make the kept-words part a `Review:` criterion that compares the moved refusal strings in the diff. Alternatively, let a core row assert the way-forward value Go fills, and say in D7 that this is not a wording pin.

2. **MEDIUM — D4 and its acceptance criterion against D6: the kept tests break the "one rig file" rule.**
   - D4's criterion says each package has "one rig file and no other fixture builder of a hub or scratch repository".
   - D6 keeps the tier3 smoke tests and the tier2 tmux test "as they are", and keeps the verify-parity test.
   - The smoke tests build their own repository through `smokeGitRepo`, per the CLI map in the exploration.
   - `verify_integration_test.go` runs on its own scratch repo. D6 neither keeps it nor folds it.
   - The criterion and D6 cannot both hold. Fix: exempt the kept tier2 and tier3 tests in the criterion, or have them build through the rig.

3. **MEDIUM — D3's general rule against D5's verify-gate flow and the fixer tests: D3 reaches further than its own deletion list.**
   - D3 deletes the fakes it names: `fakeGit`, `fakeIndex` and `fakeDelta`.
   - D3 also states a general rule: a scripted answer of a repository module "is replaced by that module's real code".
   - Under that rule, the scripted `verify` func and the fake `verifytree.Result` values in `verifygate_test.go` (16 tier0 tests) would go. So would the fake gatefixer deps in `verifyfixer_test.go` and `planfixer_test.go`, since `verifytree` and `gatefixer` are repository modules.
   - D5's verify-gate flow would then run the real verify, which is a subprocess test run, at a cost D9 does not foresee.
   - The record does not say whether these fakes fall under the "scripted implementation of an interface many modules fill" exemption in `PATTERN-test-stand-ins`.
   - Fix: name in D3 whether the verify and gatefixer scripts stay, with the stand-ins clause that allows them, or add them to the deletion list and state D9's expected rise.

4. **LOW — The first acceptance criterion against D10: nothing tests that `webstercore` imports only the standard library.**
   - The `PATTERN-leaf-packages` entry carries no `(test)`, so D10's new background section is held by review.
   - Yet the criterion is phrased as something a test checks, and the new entry is marked `(test)`, which only the D8 cap backs.
   - Fix: either mark the import-set criterion `Review:` or name the scan that checks it.

5. **LOW — D9 compares figures from two different sources.**
   - The "before" git calls come from the package's tier1 baseline, which only ever falls and was kept from an earlier `finalize`.
   - The "after" figure comes from a single run of the change.
   - Fix: measure both with the same kind of run, for example a tier1 run on the merge base, or say that the baseline is the before figure on purpose.

**Pairs checked**
- D1 and D2: held. The State-based reset predicates become fact inputs. No conflict, only mapping work.
- D1 and D7: broken (finding 1).
- D2 and D7: held. Already-pure functions keep their tier0 tests, and a moved rule's test goes only once a row exists.
- D2 and D10: held.
- D3 and D4: held. The rig seeds through the real writers, and `planindex` is real.
- D3 and D5: broken on the verify-gate and fixer scripts (finding 3). Held on `MasterHandle`, which stands for the LLM session.
- D3 and D6: held. The CLI's master script stands for the LLM.
- D3 and D9: held. A rise in cost is allowed if it is stated.
- D4 and D6: broken (finding 2).
- D4 and D8: held. The cap counts call sites after the cut, with one rig per package.
- D5 and D7: held. The parent-merge wedge is kept explicitly, and D7 deletes a past-finding test only when a row or flow covers it.
- D5 and D9: held, apart from finding 3's unforeseen cost.
- D6 and the `baseline-stale-branch` open risk: held, since the risk is recorded.
- D7 and D2 on the duplicate `Regression330` tests: held. The rebaseline-after-binding rule moves to the core as one row.
- D8 and D9: held.
- D10 and D1, and the first criterion: weak (finding 4).
- D9 and its criterion: held, apart from finding 5.
- The `PATTERN-test-only-code` constraint and D2: held.
- The scope's "Out" line on kits and D3: held. The deleted fakes are test files, not exports.

No further tool calls were made.

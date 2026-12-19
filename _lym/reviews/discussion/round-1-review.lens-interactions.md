```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens. I checked each pair of decisions in the record that act on the same state, plus each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D4 × D7 (kept standing-fake tests against the deletion rule): held. D7 keeps them while no flow reaches their wiring.
- D4 × D2/D3 (a choice a kept standing fake reaches becomes a row): held.
- D4 × D11 (removed stand-ins against the inventory rows): **broken** (F2).
- D4 × D6 × Constraint `envkit.LandingDeps` (stand-ins in the new landingshed flows): **broken** (F1).
- D6 batch flow × D2 (failing member, bisection and culprit become rows): held.
- D5 × D6 × Notes (landingshed flows in the external test package against `verifygate_integration_test.go`): **broken** (F4).
- D5 × D7 (gitrepo's own rig against "no cap"): **broken** (F5).
- D7 × D9 (deletion by the redundancy report, run after rows and flows exist): held.
- D9 ordering × the test-count gate × D8 baseline raise: **broken** (F3).
- D8 × D9 (before-figures ahead of the first test edit, report runs later): held.
- D8 × D7 (caps and after-figures both measured post-cut): held.
- D2 × Constraint `PATTERN-file-length` (finalize.go shrinks, its entry is lowered): held. Only landingshed and fabricengine reach the ratchet, and each belongs to one card stream.
- D1 × D3 × criterion "fabriccore holds no single-case test" (fold plus the rows D3 sends): held.
- D9 × its acceptance criterion (where the `redundancy:` line comes from): **broken** (F6).
- D10 × D2 (leaf section and import test against stdlib-only): held.
- D6 gitrepo × D7 (parity-held reads are no flow step): held.

**Findings**

F1. BLOCKING, design. Location: `_lym/discussion/decision-record.md` D6 (landingshed bullet), Constraints (`envkit.LandingDeps`), D4.
- The record names no way to build the landingshed flows' `Deps` that obeys both D4 and D6.
- The only shared `Deps` builder it names is `envkit.LandingDeps`. That builder sets `Shuttle: &shedfake.MergeShuttle{}`, which D6 bars in a new flow. It also fills `TaskHead`, `MergesClean`, `IsAncestor` and `DetachState` with hand-written closures, which are fabricengine stand-ins that D4 says no new test uses. Evidence: `internal/testkit/envkit/envkit.go:241`, `:245`, `:272-278`.
- The batch flow also needs `Deps.MemberDeps`. Production fills it only in `internal/loomcli/landingdeps.go:219`, and the copy envkit builds returns an error (`envkit.go:279-281`). `takeBatch` skips such a member (`internal/landingshed/finalize_batch.go:132-136`), so the two-member batch could never form.
- A closure the test writes for `MemberDeps` would be a new stand-in of loomcli's wiring.
- Fix: D6 names how each flow gets real `Deps`, including `MemberDeps` and the member's `TaskHead`, without a new stand-in. One route is the loomcli wiring from the external test package; the other is a changed envkit builder, in which case the Constraint changes with it.

F2. MEDIUM, consistency. Location: D11 against D4's exception clause, and the D11 acceptance criterion.
- D4 keeps some removed stand-ins for the standing-fake tests that build on them: the git closures and `recordingParentMerger` under the fixer, PR and conflict tests, and `fakeSubstrates` under `teardown_test.go`'s PR close.
- D11 and its criterion still mark every stand-in "D4 removes" as done. Those rows would read done while the stand-in still sits in the test files. Evidence: decision-record D4 (para. 3) and D11; `internal/pairteardown/teardown_test.go:39`, `internal/landingshed/finalize_test.go:30`.
- Fix: D11 gives such a row a third state, kept only for the named standing-fake tests, and the criterion follows.

F3. MEDIUM, design. Location: D9 ordering (flows before the deletion cards), D7 (three new `builderbudget_test.go`), D8 (baseline raise).
- The new broad flows, the rig tests and the cap tests land before any deletion card. Each card's gate then sees the package's test count above the merge base's, and per `pattern/PATTERN-test-speed.md:424-428` that fails the tier run.
- D8 names `lym gate baseline raise` only for a package past its cost baseline. Nothing says the raise is needed for the test count in the cards between the flows and the deletions.
- Per `PATTERN-test-speed.md:429`, that raise also drops the package's cost baselines until landing. The cost judgment D8's rationale counts on would then be gone during those cards.
- Fix: D8 or D9 states that each package's raise is made, with its reason, before its first flow or cap card. It also states how the dropped cost baselines bear on D8's figures.

F4. LOW, consistency. Location: D5 against the third Notes bullet.
- D5 puts landingshed's flows in its external test package. The Notes name `internal/landingshed/verifygate_integration_test.go`, a `package landingshed` file (line 7), as a start of those flows.
- D6's narrowed-verify flow therefore cannot grow inside that file.
- Fix: the note says the file's case moves into the external package, or D5 names it as the exception.

F5. MEDIUM, design. Location: D7 ("`gitrepo` takes no cap") against D5 (the gitrepo rig).
- D7's reason is that gitrepo's builders are its own and the helper counts only `hubforge` and `gitkit` calls. But gitrepo's tests make about 360 `gitkit` call sites (`gitkit.Git` 162, `gitkit.MustRun` 137, and so on), and `scankit/buildercalls.go` lists `internal/gitkit` as a builder package.
- So the D5 rig and the D6 flows would be counted, and the reason for "no cap" is false. D7's own rationale ("one-run cuts regrew, which a cap stops") then argues for a gitrepo cap.
- The same false reason appears in support-log Rejected alternatives.
- Fix: give gitrepo a cap, or a true reason for having none.

F6. MEDIUM, consistency. Location: the D9 acceptance criterion.
- The criterion asks for the `redundancy: <pkg> (<n> tests)` line "from its own D9 scratch file". The line goes only to stderr (`cmd/testtiming/redundancy.go`, the `fmt.Fprintf(os.Stderr, "redundancy: %s (%d tests)\n", …)` line), and D9 itself calls it the stderr line.
- A reviewer cannot find it in the file, so the criterion cannot be checked as written.
- Fix: the criterion reads the line from the run's stderr captured in the report card, or names a figure the file holds.

**Tool calls**
1. `internal/testkit/envkit/envkit.go:270-290` and `internal/fabriccli/anchordeps.go:85-140`: the context lacked envkit's `MemberDeps` closure and the rest of its `Deps` seams, which F1 needed. The anchor-deps read was for the D6 anchor flow and gave no finding.

I created no throwaway repositories.

# Support log — test-cut-landing-fabric

## Interview

### Turn 1 — exploration

Autonomous mode: no operator answers.
Five explore subagents mapped `landingshed`, `fabriccore` with `fabricengine`, `fabriccli`, `pairteardown` and `gitrepo`.
The writer read the model commits' stats, `PATTERN-test-speed`, `PATTERN-test-stand-ins`, `PATTERN-fabric-core`, `PATTERN-landing`, `PATTERN-loom-core`, the leaf-packages background, the stand-in inventory and the sibling record of `test-cut-webster`.
Findings that shaped the design:

- `landingshed`: nearly all tests are tier0 fixture flows through `Finalize` over hand-written stand-ins of `fabricengine`, `verifytree`, `mergeresolve`, `seatengine`, `shuttleengine` and `pullrequest`; few tier1 tests; nine near-parallel fixtures; heavy wording pins; `finalize.go` on the file-length ratchet.
- `fabricengine` already holds broad flows only, with a builder cap; `fabriccore` is tables with a few single-case error tests and no clear duplicates.
- `fabriccli`: many integration tests re-check engine flows; `anchor_test.go` runs over `anchorFake`; `hubforge` imports `fabriccli`.
- `pairteardown`: `Teardown` is tested at tier0 through `fakeSubstrates`; several pure functions exist; each tier1 file builds its own hub.
- `gitrepo`: mostly tier1 per-operation tests over package-local scratch builders; a parity test against git; a few pure decisions (push destination, classifiers, push round outcome) proved only through git.
- `lym gate report` showed tier2 baselines and no tier1 baseline for the git-running packages on 2026-12-19.
- The board shows the open bug `testtiming-redundancy-memory` and the running `fixture-pair-add-followup-603b7a`, which edits `gitrepo`'s push code.

### Turn 2 — design, self-decided

Every question was auto-picked; see the question ledger.
Questions: depth per package; a landing core package or in-package functions; where fabriccli's, pairteardown's and gitrepo's rules go; which stand-ins go; which flows; caps; figures; the redundancy runs; PATTERN changes; the inventory.

### Turn 3 — lens review

Every lens fork returned a report: interactions, existing-paths, bound-breaker, walkthrough, board-scope and leanness.

- interactions 1, walkthrough 2, bound-breaker 2 (removed stand-ins hold up kept standing fakes): merged and fixed; D4 keeps a removed stand-in for the standing-fake tests that build on it, and the criterion follows.
- interactions 2 (D7 could delete D4's kept tests): fixed; D7 keeps them while no flow reaches their wiring, and the review criterion checks they remain.
- interactions 3, walkthrough 3, bound-breaker 3 (batch flow needs a fixer and a live member): merged and fixed; failing member, bisection and culprit become D2 rows, the batch flow lands two passing members, and liveness rests on `parentlock.ProcessAlive` (`internal/parentlock/store.go`), checked by grep; the assumption is recorded.
- interactions 4, walkthrough 1 (shared `-out` file refuses the tier2 run): merged and fixed; one file per package in D9.
- interactions 6 (parallel cards overlap redundancy runs): fixed; D9 runs them serially in one card before the deletion cards.
- interactions 5, walkthrough 4, bound-breaker 4 (`gitrepo` rig placement against kept internal tests): merged and fixed; the rig lives in `package gitrepo` with exported names, and the rationale is corrected.
- bound-breaker 1 (`hubforge` depends on `landingshed` and `pairteardown` too): fixed in D5 and `relevant.md`, confirmed by `go list -deps ./internal/hubforge`.
- bound-breaker 5 (`MergeShuttle` in the flows' starting file): fixed; D6 keeps the existing use and bars a new one.
- bound-breaker 6 (serial runs do not bound one run's growth): fixed in D9's rationale; the open risk stays with the parent.
- interactions 7 (D1 "fold only" against D3's new rows): fixed in D1.
- existing-paths 1 (ratchet entries must drop with the file): fixed in Constraints, and a shared-file open risk added.
- existing-paths 2 (`docs/overview.md` lacks `landingcore`): fixed in Scope and a review criterion.
- existing-paths 3 (`envkit.LandingDeps`): fixed in Constraints.
- existing-paths 4 (`PATTERN-loom-core` wording): rejected as a change; it stays true with `landingcore` read as landing's, noted for the plan writer.
- walkthrough 5 (no tier1 baseline): fixed in D8's rationale.
- board-scope 1 (`fixture-pair-add-followup-603b7a`): kept as an open risk, now phrased as a question for the parent.
- board-scope 2 (`test-cut-dobby-batten` relies on `pairteardown` rules): rejected; D7 keeps every rule in a row or flow step.
- leanness 1, 2, 3, 4, 5, 6: fixed; Scope points at decisions, D1 moves its evidence to the rationale, D6 points at D4, the note drops D8's order, the empty auto-mode bullet and the text-only open risk go.
- leanness 7: fixed in part; the PATTERN lines that every card holds collapse to one.
- leanness 8: fixed; `relevant.md` names the push files.

## Rejected alternatives

- Pure functions inside `landingshed` instead of a leaf core: rejected, since `finalize.go` is over the length cap and a leaf makes "no I/O" checkable.
- A `pairteardowncore` or `gitrepocore` package: rejected; each has too few rules.
- A full second pass over `fabricengine` and `fabriccore`: rejected; the model commits already took the method there.
  D3's `fabricengine` rule moves are no second pass: they take only the rules engine code still decides that a broad flow alone holds.
- New GitHub or LLM stand-ins so PR, fixer and conflict paths get flows: rejected as out of scope.
  `internal/testkit/ghrec` holds only the pull-request-edit recording, and a recording is made only against real GitHub, so `fakePullRequestAPI` and `closeRecordingAPI` stay;
  the PR session tests already run `shuttleengine.Runner` over `tmuxrec`, and `fakeFixerSeats` stays since no seat runs over `tmuxrec`.
- A PATTERN entry for the cut: rejected; the parent ruled the same for the sibling runs.

## Review rounds

### Round 1

- F1: the batch and narrowed-gate flows are dropped for rows, since only `loomcli`'s unexported builders fill their seams; the local-landing flow builds its Deps in a new rig builder, and the Auto-mode assumption bullet is gone.
- F2: `fakePRSessions` is gone from the kept fakes; the rationale rests on `ghrec`'s one recording and `tmuxrec`.
- F4: `gitrepo` takes a builder cap, reversing the rejected alternative.
- F5, F12: D8 states the test-count raise and pins the `latest.git_calls` read.
- F7: D3 names the `fabricengine` rules that move.
- F6, F8, F10, F11, F13: the criteria, inventory states, move lists and notes are corrected.
- F3, F9: decisions for the parent.

## Question ledger

- Q1 (auto-pick): depth per package — full method for `landingshed`, `pairteardown`, `fabriccli`; rule moves and a fold for `gitrepo`; rule moves only for `fabricengine`; fold only for `fabriccore` (D1).
- Q2 (auto-pick): `landingshed`'s rules go to a new leaf `internal/landingcore`; the PR resolver stays (D2).
- Q3 (auto-pick): `fabriccli`'s verb rules go to `fabriccore`, its CLI-only choices stay pure in place; `pairteardown` and `gitrepo` keep pure functions in place (D3).
- Q4 (auto-pick): stand-ins a real module can replace go; LLM and GitHub ones stay as standing fakes with no new use (D4).
- Q5 (auto-pick): builder caps for `landingshed`, `pairteardown`, `fabriccli` and `gitrepo`; `fabricengine`'s lowered (D7).
- Q6 (auto-pick): redundancy runs one package at a time because of `testtiming-redundancy-memory` (D9).
- Q7 (auto-pick): no PATTERN entry; a `landingcore` leaf section (D10).
- Q8 (auto-pick): the stand-in inventory rows follow the cut (D11).

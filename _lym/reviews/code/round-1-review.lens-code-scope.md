```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision that asks for it.

## Decisions (board entry `## Goal` plus `Added after Discussion`)

- **G1 Aim**: rewrite the tests of `internal/battencli` as a few broad flow tests, each over one fixture.
  - Built by C1, C2 and C3.
  - Only partly built: `landpull_integration_test.go` keeps one hub copy per row (finding S3).
- **G2 Done when 1**: every old behaviour is asserted by a flow, or the change description names why it is dropped.
  - Built by C1 for most behaviours.
  - One behaviour is dropped and not named (finding S2).
- **G3 Done when 2**: the package's git calls per tier run fall by at least half.
  - Not built (finding S1).
- **A1 Added after Discussion** (parent): no filtered measurement calls; rank flows by reading the fixture sites; take the after figure from the verify gate's record; rewrite tier1 only and keep tier0.
  - No measurement calls were made: met.
  - Tier1 only: met, apart from the one-line isolation fix in C4.
  - After figure from the verify gate's record: not taken (finding S4).

## Changes

- **C1** — delete the narrow tier1 files and add the flows (`createflow`, `pairflow`, `runshedflow`, `teardownflow`, `cancelflow`, `readoptflow`, `dobbyflow`, `catchupflow`, `beamflow`). Traces to G1 and G2.
- **C2** — `flowrig_integration_test.go` takes the shared templates and helpers, and folds the one-pair, two-pair and lone-beam templates into `taskHub`, `threePairHub` and `beamTemplate`. Traces to G1.
- **C3** — `passgate_integration_test.go` rows share one hub. Traces to G1.
- **C4** — `wire_seams_test.go` adds `t.Setenv("XDG_STATE_HOME", …)` to a tier0 test. This is forced: fix commit 3e0753b25 isolates the state the flows share. It is the only tier0 edit, and the focus directive names it, so it raises no finding.
- **C5** — the `docs/research/test-git-call-sources.md` preamble and its `README.md` index entry record the rewrite. Forced by `PATTERN-research-preamble`, but its content falls short of A1 (S4).
- **C6** — `pattern/PATTERN-pair-remote.md` names the new flow step in place of the deleted test. Forced by C1.

No change traces to nothing: no unrequested scope.

## Findings

- **S1 — BLOCKING, scope.** `docs/research/test-git-call-sources.md` (outcome), `_lym/landing/summary.md` ("To check").
  - The change does not deliver G3.
  - `lym gate report --slug battencli-broad-flow-tests` gives the latest tier1 `git_calls` of `internal/battencli` as 5436. It was measured 2026-12-19 13:08:57 by the darn-write verify call on HEAD, which started after the last commit at 13:06:04.
  - The package baseline is 8476, and the board entry cites about 8586. Both cover the same git-spawning tests: the package holds no tier2 test, so its whole git cost is in tier1.
  - 5436 is a fall of about 36% against 8476, short of the 50% the board entry asks for.
  - Evidence: `package_costs` in the gate report; grep of `tiergate.Require(t, 2)` in `internal/battencli` found none.
- **S2 — MEDIUM, scope.** `internal/battencli/beamflow_integration_test.go` (`seedBeamFlowBoard`, lines ~60–99 of diff piece 003; the guard, members and land-refusal steps, ~333–416).
  - The deleted `beamland_integration_test.go` put the grouping project `g` and its task `t` under the beam `outer`.
  - It asserted that `beamMembers(outer)` and `BeamLandRefusal(outer)` reach that task through the grouping project: "the open entry t ", and `t` listed with `HasPair` false.
  - The new board puts `g` at top level, outside every beam. The member and refusal steps now see only `b`'s direct task `left` and the sub-beam `inner`.
  - So membership through a nested grouping project is no longer asserted, and the summary's list of behaviours "no longer asserted as before" does not name it.
  - Evidence: deleted beamland lines 535–543 and 618–654 (diff piece 004); new `seedBeamFlowBoard` entries (diff piece 003, lines 68–78).
- **S3 — MEDIUM, scope.** `internal/battencli/landpull_integration_test.go:47-49`.
  - G1 asks for the narrow tests to be replaced by flows. `TestLandDeps_PullWithAnOwedLandingPush` is a tier1, git-backed test that still copies one hub for each of its six rows.
  - The change leaves it untouched, and neither the commit message nor the summary names why.
  - The summary says "Only the git-backed tests are rewritten" and the commit message says "internal/battencli's tier1 tests become a few broad flows", so the file falls inside the stated scope.
  - It is one of the fixture sites left standing against G3.
  - Evidence: `landpull_integration_test.go` lines 22–49 as read.
- **S4 — MEDIUM, scope.** `docs/research/test-git-call-sources.md` (preamble lines 27–30), `docs/research/README.md` (index entry), `_lym/landing/summary.md` ("To check").
  - A1 says to "take the after figure from the verify gate's record".
  - The preamble and index entry say "with no after figure measured in that change".
  - The summary says "None of the new flows has run yet" and defers the comparison to a later run.
  - The verify gate's record does hold the after figure, 5436 tier1 git calls on HEAD. Earlier gate calls also ran the flows: darn-write at 12:45 failed 8, the one at 12:46 failed 1, and the fix commits answer those failures.
  - Evidence: `lym gate report` calls and `package_costs`; decision record, "Added after Discussion (parent, 2026-12-19)".

## Tool calls
1. `git show --stat` and the diff of 3e0753b25 for `wire_seams_test.go`: my context had the hunk but not which commit made it or that commit's stated purpose, which I needed to trace C4.
2. `sed -n 20,60p internal/battencli/landpull_integration_test.go`: my context had only a grep of that file, and I needed its rows and fixture sites to judge whether G1 covers it.

I created no throwaway repositories.

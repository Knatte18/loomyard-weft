```yaml
lens: code-scope
outcome: reported
```

The code-scope lens: trace each change in the diff to the decisions in the amended board entry, and flag scope gaps both ways.

**Decisions (from the `## Goal` body under Delivers / Takes / Exports, plus the four Added after Discussion entries):**
- G-D1: the D1 clauses that apply here. A goes first, new landingshed and runpusher rows sit in new files of their own, B and C leave `landingdeps.go` alone, and export and builderbudget change only under D2.
- G-D2: one template per hub shape, one copy helper that every `hubforge.Copy*` call goes through, cleanup registered on each copy, and the cleanup waits on a timer inside a select.
- G-D3: the queue keeps four flows, with landingshed rows first.
- G-D4: parent push keeps two flows, local landing keeps its real-merge steps, with runpusher and landingshed rows first.
- G-D5: rules move from the four wiring files into new loomcore files, the guards stay, the reads, wiringfamily and wiring tests keep one step per seam kind, and the ratchet entries drop.
- G-D8 and G-D9: they hold for every test kept or cut.
- G-D10: the landing lowers the baselines its change beats and sets tier1's, states no baseline raise for `internal/loomcli`, and a family over its bar drops more steps.
- AaD-1 (D8 answers aim 2): no gitrepo or engine read change.
- AaD-2 (A depends on autonomy-two-levels), AaD-3 (aim 2 by D8), AaD-4 (D, E and F wait on the two tasks): ordering only, nothing in the diff.

**Changes → decision:**
1. `copyHubTemplate`, the registrations folded into the pair, pushed-pair, beam, backend-pair, queue and providerless hubs, the copies switched over in every family file (history, records, prepush, pusher, aheadawait, tier2 smoke and driverbootstrap included), the redundant `waitForFixtureProcessesToExit` calls dropped, and the ticker wait → G-D2. A grep found no `hubforge.Copy*` call outside `smoke_helpers_test.go`.
2. `finalize_queue_*` cuts, plus `landingshed/finalize_queue_rules_test.go` → G-D3.
3. Parent push and local landing cuts, plus `runpusher/parent_cases_test.go` and `landingshed/locallanding_rules_test.go` → G-D4. Commit e41b83a9 rewords C's own new file, so it is forced by this change.
4. The new loomcore files `aheadreads`, `commitpathspecs`, `landingreads`, `landrecheck`, `wiringseams` and `runnotices`, their callers in the four wiring files, the moved unit tests and the ratchet entries → G-D5. Part of this goes beyond D5; see finding 3.
5. Reads, wiringfamily and wiring test cuts and re-entries through constructors and members (`seamDeps`, `newDecisionDeps`, `ownerOf`, `peersVerb`, `raddleCheckFor`, `wireTreeScope`) → G-D5 and G-D9.
6. `cmd/lym/filelength_test.go` → G-D5.
7. The rename of `TestWiring_RunAutonomy…OverABeamAndItsTask` and its move to the pair hub → G-D2 (template fold) and G-D5.
8. The change description's figures → G-D1 and G-D10 statements.

**Decision → changes:** G-D1: 2, 3, 4 and 6. G-D2: 1 and 7. G-D3: 2. G-D4: 3. G-D5: 4, 5 and 6. G-D8 and AaD-1: no gitrepo change, which holds. G-D9: 5. G-D10: only the "no baseline raise" statement and the per-family drops; setting the tier1 baseline and lowering the tier2 baseline have no change (finding 1). AaD-2 to AaD-4: ordering only, nothing to build in the diff.

**Findings:**

1. **MEDIUM, scope.** Location: `_lym/landing/summary.md:95`. G-D10's "the landing lowers the baselines its change beats (tier1 has none yet, so this landing sets it)" is built by no change.
   - Evidence: the decision record's Goal, line 20 ("D10 clauses built here: the landing lowers the baselines its change beats …"), and the summary's line 95, which says only "No package cost baseline is raised".
   - The diff touches no baseline file: a search for baseline files under `*.json`, `*.yaml` and `*.yml` found none in the tree.
   - The tier2 baseline from Constraints (21,703 git calls) is neither lowered nor restated, and no tier1 baseline is stated as set.
   - Fix: set or lower the baselines through the gate's baseline verb and state the before and after values in the change description. If that write lives outside this diff, state that.
2. **LOW, design.** Location: `internal/loomcli/smoke_helpers_test.go:446-449`. G-D2 and the Goal ask the cleanup to wait "on a timer inside a select"; the code waits on a bare ticker receive, `<-poll.C`, with no `select`.
   - Evidence: the Goal at decision-record line 20, D2 at line 78, and the diff in part 6, lines 144-147.
   - The claim that `costkit` leaves the wait uncounted rests on D2's select wording; the change description's "counted no sleep seconds" is the only figure that backs this form.
   - Fix: wait in a `select` on the ticker's channel as asked, or cite the `costkit` rule showing a plain channel receive goes uncounted too.
3. **LOW, scope.** Location: `internal/loomcore/runnotices.go` and `internal/loomcore/landingreads.go:516-528`. D5 moves "rules … decide between their reads, such as a pathspec, an ordering of commits and records, or a failure kind". The diff also moves pure string formatting that decides between no reads.
   - The moved formatting: commit subjects (`RunCommitSubject` and its nine kinds, `DropLandedPullRequestSubject`, `BeamYamlWithoutForkedAccountsSubject`), `ParentNoticeLine`, `SketchRefusedNotice`, `BeamUpWarningLine`, the ref-name helpers (`LocalBranchRef`, `OriginTrackingRef`, `FirstParentRevision`) and `BeamStartCommand`.
   - Evidence: decision record D5, line 120; diff part 11, lines 247-335 and 515-528.
   - The record licenses no relocation of wording that decides between no reads. It adds loomcore surface and a test file the goal did not ask for, though it does shrink `wiring.go`.
   - Fix: keep the subjects and notice wording where they were used, or record the wider reading of D5 as a parent decision.

No throwaway repository was created.

Tool calls:
1. Grep for `hubforge.Copy` in `internal/loomcli` outside `smoke_helpers_test.go`, and for tracked cost baseline files plus the diff stat of config and doc files. My context lacked whether any raw copy call remained and whether a baseline file exists for G-D2 and G-D10.

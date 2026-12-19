---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-scope
    location: docs/research/test-git-call-sources.md:29
    summary: The package's git calls fall from 8476 to 5436, about 36 percent, short of the halving the board entry's Done when asks for
    fix: "The bar is a tier1 git_calls figure for internal/battencli at or below 4238 (half of the 8476 baseline; the board entry cites about 8586, half 4293). The verify gate's record on HEAD (lym gate report --slug battencli-broad-flow-tests, package_costs, measured 2026-12-19T13:08:57 by the darn-write call after the last commit) gives 5436. The package has no tier2 test, so both figures cover the same tests. Candidates read that still rebuild fixtures: landpull_integration_test.go:49 copies one hub per row; teardownflow_integration_test.go holds four tests that each copy their own hub (two of taskHub, one taskBenchHub, one plain shape); pairflow, runshedflow and readoptflow each copy taskHub; catchupflow's corruption rows copy threePairHub once per row by design. Their git cost was not measured, so it is unverified that folding them reaches 4238. Choices for the run's parent: accept 5436 as the result and drop the halving bar, or keep the bar and have further flows folded (the candidates above first) until a verify run reports 4238 or less."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/battencli/cancelflow_integration_test.go:129
    summary: The cancel flow installs the process-global Bolt replay registration before it copies its hub, which PATTERN-test-isolation forbids
    fix: "In TestBattenCancelFlowAcrossEveryRunShapeOverOneHub swap lines 129 and 130, so h := copyRegistered(t, &threePairHub) runs first and boardkit.InstallReplay(t) runs after it, as beamflow_integration_test.go already orders them."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-scope
    location: docs/research/test-git-call-sources.md:29
    summary: The study's preamble and index entry say no after figure was measured, and the change description says none of the flows has run, though the verify gate's record holds 5436 git calls on HEAD
    fix: "In docs/research/test-git-call-sources.md line 29 replace 'with no after figure measured in that change' with a figure clause such as 'a fall from 8,476 git processes to 5,436 in the package's tier1 run on the tree that lands', and make the same replacement in the matching outcome sentence of docs/research/README.md line 598, so the two still agree. In _lym/landing/summary.md replace the To check bullet 'None of the new flows has run yet; …' with nothing (the flows passed the verify run) and replace the bullet 'The aim is a halving …' with a line stating the before and after figures, 8,476 and 5,436 git processes, a fall of about 36 percent."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/battencli/beamflow_integration_test.go:54
    summary: Beam membership through a grouping project under the beam is no longer asserted, and the change description does not name the drop
    fix: "In seedBeamFlowBoard add a grouping project under b and a task in it, for example {\"slug\": \"bgroup\", \"kind\": \"project\", \"project\": \"b\"} and {\"slug\": \"nested\", \"kind\": \"task\", \"project\": \"bgroup\"} (the loop already releases tasks; do not add bgroup to the SetOwners beam list). In the step MemberHoldsAPairOnlyThroughARegisteredWorktree assert that nested is listed with HasPair false, and in BeamWithMembersIsRefusedNamingEachOpenEntry add \"the open entry nested \" to the wanted substrings. Unverified: that no earlier step of the flow trips on the new entries; the deleted beamland test asserted the same walk through a grouping project (its task t under g under outer), so beamMembers reaches it. Alternatively name the drop in _lym/landing/summary.md under 'Behaviours no longer asserted as before'."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/battencli/landpull_integration_test.go:49
    summary: TestLandDeps_PullWithAnOwedLandingPush is a git-backed tier1 test that still copies one hub per row, inside the rewrite's stated scope, and nothing names why it stays
    fix: "Move the hub copy at line 49 out of the row loop into the test body and run the rows in order over that one copy, each row restoring what it changes, or, if a row cannot share the hub, add a line to _lym/landing/summary.md's design decisions naming landpull_integration_test.go and why its rows keep a copy each. Unverified: what each row writes to the hub, since only lines 22-49 were read."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/catchupflow_integration_test.go:329
    summary: The unreachable-prime step restores the prime's records origin URL only inside f.onStart, so a push that fails before the prime is handed over leaves the shared hub's remote broken for the later steps
    fix: "In the step An_unreachable_prime_origin_hands_the_prime_to_the_pusher_and_still_pushes_the_pair add t.Cleanup(func() { gitkit.Git(t, records, \"remote\", \"set-url\", \"origin\", url) }) right after the set-url to http://127.0.0.1:1/x, keeping the onStart restore."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/readoptflow_integration_test.go:146
    summary: The transport-failure step restores the prime worktree's and prime records' origin URLs only in the Sleep seam, so a reconcile that fails without sleeping leaves every later row on a dead port
    fix: "In AResumeReconcileRetriesATransportFailureAndResumesOnceOriginAnswers, inside the loop right after originURLs[i] is read, register t.Cleanup(func() { gitkit.Git(t, repo, \"remote\", \"set-url\", \"origin\", url) }) with repo and the read URL captured in loop-local variables, keeping the restore in Sleep."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/catchupflow_integration_test.go:227
    summary: The fsck step deletes alpha's tracking ref and its cleanup removes only the lock file, so the later push and resume steps run over a pair state no old test had
    fix: "Before the update-ref -d at line 227 read the ref's value (tip := gitkit.Git(t, code, \"rev-parse\", ref)), and in the step's t.Cleanup, after removing the lock file, put it back with gitkit.Git(t, code, \"update-ref\", ref, tip)."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/battencli/dobbyflow_integration_test.go:347
    summary: The view-reader step writes the prime dobby's state record and never removes it, against the test doc's claim that each step leaves the hub clean
    fix: "In dobbyFlowViewReader register t.Cleanup(func() { if err := os.Remove(geom.StatePath); err != nil && !os.IsNotExist(err) { t.Errorf(...) } }) right after the dobbyengine.UpdateState call, so the later steps read a hub with no dobby state record."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/battencli/teardownflow_integration_test.go:120
    summary: The comment says the resume must finish either way, but the code recreates a missing local branch first, so only the local-and-remote-left state is ever resumed, and the change description's To check leaves open which state runs
    fix: "Reword lines 117-121 to say the flow always resumes the local-and-remote-left state, recreating the local branch when the refused deletion removed it, and that the remote-only-left state is not run; in _lym/landing/summary.md change the bullet on the two half-finished removal states to say the run exercises local-and-remote-left only, and drop the To check bullet asking which state the run reproduced."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/wire_test.go:781
    summary: The comment still names the deleted TestBattenIntegration_Rows as where the present-pair case lives
    fix: "In wire_test.go line 781 replace '(TestBattenIntegration_Rows)' with '(TestTaskPair_ServesEverySeamAndRowThenTearsDownOnAResumedRun)', the flow whose TaskWorktreeSeams and CreateRowIsIdempotent steps run over a present pair."
---

### [BLOCKING] The git-call halving the board entry asks for is not reached

**Location:** docs/research/test-git-call-sources.md:29

**Issue:** The board entry's second Done when asks the package's git calls per tier run to fall by at least half. The verify gate's record on HEAD gives 5436 tier1 git calls against the 8476 baseline (the package has no tier2 test, so the two count the same tests): a fall of about 36 percent. Whether folding the remaining per-test fixtures reaches the bar is not measured, so the choice goes to the run's parent.

### [BLOCKING] The cancel flow installs the Bolt replay before copying its hub

**Location:** internal/battencli/cancelflow_integration_test.go:129

**Issue:** `boardkit.InstallReplay` is a once-per-process registration that is never restored. PATTERN-test-isolation's Hub fixtures section says a test that installs a process-global seam takes its copies before installing it, and names a once-only registration among those changes. The cancel flow calls it first, then copies `threePairHub`.

### [MEDIUM] The study entries and the change description misstate the after figure

**Location:** docs/research/test-git-call-sources.md:29

**Issue:** The parent's decision says to take the after figure from the verify gate's record. That record holds 5436. The study's preamble and the index entry still say no after figure was measured. The change description says none of the flows has run yet, but three gate calls ran them and the two fix commits answer their failures. It also defers the comparison to a later run.

### [MEDIUM] Membership through a grouping project under a beam is no longer asserted

**Location:** internal/battencli/beamflow_integration_test.go:54

**Issue:** The deleted beamland test placed the grouping project `g` and its task `t` under the beam `outer`. It asserted that `beamMembers` lists `t` and that `BeamLandRefusal` names it. The new board puts `g` at top level, so the walk through a grouping project (beamland.go:115 "Parentage counts through any depth of grouping projects") runs in no flow, and the change description does not name the drop.

### [MEDIUM] landpull's rows still copy a hub each

**Location:** internal/battencli/landpull_integration_test.go:49

**Issue:** The test is tier1 and git-backed, which puts it inside the rewrite's stated scope. Its rows each copy a hub. Neither the commit message nor the change description says why it stays as it is.

### [LOW] The unreachable-prime step can leave the remote broken

**Location:** internal/battencli/catchupflow_integration_test.go:329

**Issue:** The URL goes back only in `f.onStart`. This flow's steps do not stop on a failure, so a failed push leaves later steps failing for the wrong reason.

### [LOW] The transport-failure step can leave the remotes broken

**Location:** internal/battencli/readoptflow_integration_test.go:146

**Issue:** The URLs go back only in the `Sleep` seam, and no cleanup covers a reconcile that fails without sleeping.

### [LOW] The fsck step leaves the tracking ref deleted

**Location:** internal/battencli/catchupflow_integration_test.go:227

**Issue:** The step deletes the tracking ref, and its cleanup removes only the lock. The steps after it run over a pair with no tracking ref.

### [LOW] The view-reader step leaves the dobby state record

**Location:** internal/battencli/dobbyflow_integration_test.go:347

**Issue:** The record (PID 4242) stays for the HubSlots, parked-slot and orphan steps, which contradicts the test doc.

### [LOW] The teardown flow's comment claims both resume states run

**Location:** internal/battencli/teardownflow_integration_test.go:120

**Issue:** Only the local-and-remote-left state runs. The remote-only-left state that the deleted `RemoteOnlyLeft` row covered is never resumed.

### [LOW] Stale test name in a comment

**Location:** internal/battencli/wire_test.go:781

**Issue:** The comment names `TestBattenIntegration_Rows`, which the diff deleted.

## Rejected

- The inventory `docs/research/no-fake-other-modules/fabric-batten.md` names deleted test files: it is a point-in-time research report this change does not act on.
- Deleted test names in `docs/benchmarks/test-suite-timing.md` and `test-redundancy.md`: these are measurement and generated reports, exempt from the staleness rule.

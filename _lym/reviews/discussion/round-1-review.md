---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:114
    summary: "D6's landingshed flows have no stated way to get a real Deps. The batch needs Deps.MemberDeps, which only loomcli's unexported memberLandingDeps fills in production. The member entry is written by landingqueue.Store.Join, not by a landingshed writer. The existing flow builder, newFinalizeAt over NewTestDeps, carries MergeShuttle plus the always-alive parentlock.Store and git closures that D4 removes. The auto-mode assumption leaves the batch's reachability for Plan to confirm."
    fix: "In D6's landingshed bullet and rationale, and in place of the Auto-mode assumption: (1) Name landingqueue.Store.Join (internal/landingqueue/queue.go) as the writer of the member's entry. Say its PID and StartTime are the test process's, and say the flow leaves landingqueue.Store.Alive nil, so landingqueue.Store.Live falls through to parentlock.ProcessAlive. (2) Decide how the flows fill Deps.MemberDeps, the member's TaskHead (batchMember.atEntryHead in internal/landingshed/finalize_batch.go), and for the narrowed gate ChangedPaths and GateNarrowingTrusted, with no new stand-in. Either a production builder that landingshed or loomcli exports does it (loomcli's memberLandingDeps in internal/loomcli/landingdeps.go is unexported today, so the record names the export), or the batch and narrowed-gate cases become landingcore rows and those two flows are dropped from D6 and its criterion. (3) Name the Deps builder the new flows start from in place of newFinalizeAt over landingshed.NewTestDeps (internal/landingshed/finalize_integration_test.go, internal/landingshed/export_test.go), since that builder sets Deps.Shuttle to a shedfake.MergeShuttle and carries stand-ins D4 removes. (4) State what the flow asserts of the member after the batch lands, given that no member Finalize runs. Then delete the Auto-mode assumptions bullet. Unverified: that an exported member-deps builder can run in landingshed's external test package without importing anything that itself needs a live strand."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:94
    summary: "D4 rests on a false premise. It keeps fakePRSessions, which no test declares any more: the PR session tests already run the real shuttleengine.Runner over tmuxrec at tier0. Its rationale says no admitted LLM or GitHub stand-in exists, but ghrec exists and loomcli uses it. D11 would then keep a gone fake's inventory row as open work."
    fix: "In D4, drop fakePRSessions from the kept standing fakes. Restate the rationale with the facts: internal/testkit/ghrec stands in for GitHub but holds only the pull-request-edit recording. landingshed's PR session tests already run shuttleengine.Runner over tmuxrec (prSessionWorld in internal/landingshed/prreview_session_test.go). So fakePullRequestAPI and closeRecordingAPI stay because no recording covers their scenarios, and a recording is made only against real GitHub. Then decide for fakeFixerSeats whether it stays for that reason or moves onto the tmuxrec session stand-in, and state the bound. In D11, add that the fakePRSessions row of docs/research/no-fake-other-modules/loom-landing.md is marked done, replaced by prSessionWorld over tmuxrec. In support-log.md's Rejected alternatives, correct the GitHub-or-LLM bullet the same way. Unverified: whether seatengine runs over tmuxrec at a tier the fixer tests could take."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:200
    summary: "fixture-pair-add-followup-603b7a (T2, at Code-Burler-Fix) rewrites internal/gitrepo/pushdestination.go and the push tests, while D3 moves the push-destination rules and D6 folds the push tests. No Added after Discussion entry or Decision for test-cut-landing-fabric note answers it, so it is the parent's question and D3's push move cannot be planned as final until it is answered."
    fix: "For the run's parent: choose (a) this task waits for fixture-pair-add-followup-603b7a to land, with depends_on set by the parent, so D3's push-destination move and D6's push flow are planned over its landed code; or (b) D3 drops the push-destination and record-push moves and D6's push flow leaves internal/gitrepo/pushdestination.go's tests alone, recorded as an Added after Discussion entry."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:142
    summary: "D7's reason that gitrepo takes no builder cap is false. scankit.RequireFixtureBuilderCap counts internal/gitkit calls, and gitrepo's tests make about 360 of them (gitkit.Git 162, gitkit.MustRun 137, gitkit.RevParse 29, gitkit.CommitFile 29). So the package D6 folds most is left without the guard against regrowth that D7's rationale argues for."
    fix: "In D7, replace the gitrepo sentence: internal/gitrepo/builderbudget_test.go (new) is a tier0 test over scankit.RequireFixtureBuilderCap, capping the package's call sites at the count measured after the cut. Add it to the D7 builder-cap acceptance criterion, and delete the 'A builder cap for gitrepo' bullet from support-log.md's Rejected alternatives. If the writer instead keeps gitrepo uncapped, it states a true reason in place of the false one."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:156
    summary: "The flows, rigs and cap tests land before the deletion cards (D9's order). In the cards between them, each package's test count stands above the merge base's, and PATTERN-test-speed's test-count check fails those calls. D8 names lym gate baseline raise only for a cost rise, and that raise also drops the cost baselines D8's rationale relies on."
    fix: "In D8, state that for each package whose test count rises before its deletion card lands, the first card that adds its flows, rig tests or cap test runs lym gate baseline raise <package> --reason <why>, naming the new top-level tests. State that the raise drops the package's cost baselines until landing, so no cost finding is expected in those cards, and that D8's before and after figures come from package_costs' latest cost, not from a baseline."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:219
    summary: "The D9 acceptance criterion asks for the redundancy line to be quoted from each package's scratch file, but cmd/testtiming prints that line only to stderr (runRedundancy in cmd/testtiming/redundancy.go). D9 itself calls it the stderr line, so the criterion cannot be checked as written."
    fix: "In the D9 acceptance criterion, replace 'from its own D9 scratch file' with 'as its D9 run printed it on stderr', and in D9 add that the report card copies each run's stderr redundancy line into the change description."
  - id: F7
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:72
    summary: "D3's fabricengine bullet leaves the research to Plan: 'the plan maps the engine files that have no core counterpart'. Whether any rule is still decided in engine code and held only by a broad flow is a fact D1's fabricengine depth rests on. Engine code still holds git-driven stop choices, such as weftAnchorStop and upstreamAnchorStop in internal/fabricengine/anchorstop.go."
    fix: "In D3's fabricengine bullet, replace 'the plan maps the engine files that have no core counterpart' with the rules found: each rule that engine code still decides and only a broad flow holds, named by file, moving into internal/fabriccore with a row. If the research finds none, say so and change D1's fabricengine line to 'no rule move; no flow is cut'."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:180
    summary: "D11 marks every stand-in D4 removes as done. But D4 keeps some of those stand-ins for the standing-fake tests that build on them: the git closures and recordingParentMerger under the fixer, PR and conflict tests, and fakeSubstrates under teardown_test.go's pull-request close. Those rows would read done while the stand-in is still in the test files."
    fix: "In D11, add a third case: a row of a stand-in D4 removes but keeps for named standing-fake tests says it is removed elsewhere and kept only for those tests, naming them. Update the D11 acceptance criterion to match."
  - id: F9
    severity: LOW
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:202
    summary: "testtiming-redundancy-memory (T6, running at Darn-Write) is not landed, and a redundancy run over landingshed or gitrepo may grow as the loomcli run did. Whether D9's runs wait for it is the parent's call: this run cannot set depends_on, and no Added after Discussion entry or Decision note answers it."
    fix: "For the run's parent: choose (a) D9's report card waits for testtiming-redundancy-memory to land, with depends_on set by the parent; or (b) D9's runs go ahead serially as written, accepting the memory risk of one large run."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:53
    summary: "D2 and D3 list rules to move that are already pure and table-tested at tier0, against D2's own rule that such a function stays. In landingshed these are takeBatchEntries, memberStands, judgeBatchGate, decideQueueAction and joiningRun. In gitrepo the push error classifiers mapPlainPushError, leasedPushError and lastLineHolding are already pure, with pushretry_test.go at tier0."
    fix: "In D2's queue family and D3's gitrepo bullet, state that a choice already in a pure tier0-tested function stays where it is, and that only the choices Finalize or gitrepo still decide inline over reads move. In D3, drop 'the push error classifiers' from the list of rules that become pure functions."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:92
    summary: "D4's last sentence says PATTERN-test-stand-ins names recorded git output as no stand-in of a module. The pattern names only a clock, a sleeper and a random or id source, and says a recording never stands in place of git."
    fix: "In D4's last sentence, drop 'Recorded git output' from the list, so it reads: a clock, a sleeper and an id source stay, as PATTERN-test-stand-ins names them no stand-in. If D3's classifier rows feed git stderr text, state that they are the input rows of gitrepo, the sole parser of that output under PATTERN-gitrepo-client-boundary, and that the inventory's row for those texts governs them."
  - id: F12
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:152
    summary: "D8 says to read git_calls from package_costs but not which field. Each row holds a tier-2 baseline.counts.git_calls and a latest.counts.git_calls, and a run whose package fails records no cost. The read is unpinned, so a later round must repeat the experiment."
    fix: "In D8, name the figure as latest.counts.git_calls of the package's tier 1 row in lym gate report --slug test-cut-landing-fabric's package_costs. State that a call records a package's cost only when that package passes, so a before call whose package fails is run again before its figure is read. Cite internal/gatecli/report.go's packageCostRow as the pin."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:229
    summary: "The Notes name internal/landingshed/verifygate_integration_test.go as a start of landingshed's flows, but it is a package landingshed file that sets fz.deps fields directly, while D5 puts every landingshed flow in the external test package."
    fix: "In the Notes bullet, say that verifygate_integration_test.go's case moves into the external test package when the narrowed-gate flow is built, or drop the file from the bullet."
---

### [BLOCKING] D6's landingshed flows have no reachable Deps

**Location:** `_lym/discussion/decision-record.md:114`, with the Auto-mode assumption at line 196.

**Issue:** The batch flow can form only when `Deps.MemberDeps` is set (`internal/landingshed/deps.go:251`, `finalize_gather.go:43`, `finalize_batch.go:132`).
Production fills `MemberDeps` only in `internal/loomcli/landingdeps.go:219`, through the unexported `memberLandingDeps`.
A member also stands only when its own `TaskHead` equals its entry's (`batchMember.atEntryHead`).
The record names no writer: the entry's writer is `landingqueue.Store.Join`, and liveness is `landingqueue.Store.Live`, which falls through to `parentlock.ProcessAlive` only when `Store.Alive` is nil.
The flows' starting builder, `newFinalizeAt` over `landingshed.NewTestDeps`, sets `Deps.Shuttle` to a `shedfake.MergeShuttle`.
It also carries the always-alive `parentlock.Store` and git closures that D4 removes.
`envkit.LandingDeps` hard-codes the same seams.
The narrowed-gate flow likewise needs `ChangedPaths`, `TaskHead` and `GateNarrowingTrusted`, which loomcli fills in production.
The assumption hands this reachability to Plan, which is a deferred research question.
Merged from all four lenses.

### [BLOCKING] D4's kept-fake list and rationale rest on a false premise

**Location:** `_lym/discussion/decision-record.md:94`, with D11 at line 180.

**Issue:** No test file declares `fakePRSessions`.
`internal/landingshed/prreview_session_test.go` runs the real `shuttleengine.Runner` over `tmuxrec` at tier0 (`prSessionWorld`, `countedSessions`).
`internal/testkit/ghrec` is a recorded GitHub stand-in, with `testdata/pull-request-edit.json`, and `internal/loomcli/prreview_mail_integration_test.go` uses it.
So "no LLM or GitHub stand-in that the rule admits exists yet" is false.
Which fakes stay should rest on which recordings exist.
Raised by walkthrough and bound-breaker, and by the handler.

### [MEDIUM] Overlap with fixture-pair-add-followup-603b7a is the parent's question

**Location:** `_lym/discussion/decision-record.md:200`

**Issue:** `lym board list` shows T2 running at Code-Burler-Fix in another project.
The record holds no `### Added after Discussion` entry, and the board holds no `Decision for test-cut-landing-fabric:` note.
Rewriting the same push-destination code is a design conflict with another run, which the rubric classes as `decision`.
D3's push-destination and record-push moves, and the push family of D6's gitrepo flows, cannot be planned final until the parent answers.
The rest of D3, D6 and D9 can be planned meanwhile.

### [MEDIUM] gitrepo's exemption from the builder cap rests on a false reason

**Location:** `_lym/discussion/decision-record.md:142`

**Issue:** The builder packages in `internal/testkit/scankit/buildercalls.go` are `internal/hubforge` and `internal/gitkit`.
A grep over `internal/gitrepo/*_test.go` finds about 360 `gitkit.` call sites.
Raised by interactions, walkthrough and bound-breaker.

### [MEDIUM] The test count rises before the deletions land

**Location:** `_lym/discussion/decision-record.md:156`

**Issue:** `pattern/PATTERN-test-speed.md`, under "A package holds to its test count", fails a tier run whose package count passes the merge base's.
The rise that admits it also drops the package's cost baselines.
D8 asks for a raise only past the cost baseline, and D9 orders the flows ahead of the deletions.

### [MEDIUM] The D9 criterion reads a line the scratch file does not hold

**Location:** `_lym/discussion/decision-record.md:219`

**Issue:** `runRedundancy` writes `redundancy: %s (%d tests)` with `fmt.Fprintf(os.Stderr, ...)`, and `renderPackage` writes a different line into the file.
Raised by interactions, walkthrough and bound-breaker.

### [MEDIUM] fabricengine's rule moves are left for Plan to find

**Location:** `_lym/discussion/decision-record.md:72`

**Issue:** D1 says fabricengine gets rule moves for any rule still decided in engine code, and D3 leaves the mapping to the plan.
Whether such rules exist is a fact the design rests on.
`internal/fabricengine/anchorstop.go`'s `weftAnchorStop` and `upstreamAnchorStop` decide over git reads in engine code; whether a flow alone holds them is not established.

### [MEDIUM] D11 marks kept-for-tests stand-ins as done

**Location:** `_lym/discussion/decision-record.md:180`

**Issue:** D4's third paragraph keeps removed stand-ins for standing-fake tests, and D11 has only two row states.

### [LOW] Waiting for testtiming-redundancy-memory is the parent's call

**Location:** `_lym/discussion/decision-record.md:202`

**Issue:** T6 is running at Darn-Write.
The serial order in D9 keeps runs from adding up, but bounds no single run.
The bound is T6's fix, and whether to wait for it needs `depends_on`, which only the parent can set.

### [LOW] Move lists name rules that are already pure

**Location:** `_lym/discussion/decision-record.md:53`

**Issue:** `internal/landingshed/finalize_batch.go`, `finalize_queue.go` and `finalize_join.go` already hold the queue choices as pure functions with tier0 tests.
`internal/gitrepo/push.go`'s classifiers are pure, and `pushretry_test.go` is tier0.

### [LOW] D4 misquotes PATTERN-test-stand-ins on recorded git output

**Location:** `_lym/discussion/decision-record.md:92`

**Issue:** `pattern/PATTERN-test-stand-ins.md` lists only a clock, a sleeper and a random or id source under what is not a stand-in.
Its "Git, hubs and repositories are always real" section bars a recording in place of git.

### [LOW] D8's git_calls read is unpinned

**Location:** `_lym/discussion/decision-record.md:152`

**Issue:** `packageCostRow` in `internal/gatecli/report.go` holds both `baseline` and `latest`.
Today's report holds only tier-2 baselines for these packages.

### [LOW] A Notes starting file contradicts D5's package rule

**Location:** `_lym/discussion/decision-record.md:229`

**Issue:** `internal/landingshed/verifygate_integration_test.go` opens `package landingshed` and sets `GateNarrowingTrusted` on the fixture's deps.

## Rejected

- existing-paths finding 2, the member's end state after a batch: folded into F1's fix, item (4), since it is part of choosing how the batch flow is built.
- bound-breaker F5, `newFinalizeAt` sets a `MergeShuttle`: folded into F1, which covers the flows' Deps builder.
- bound-breaker F9's class `decision`: kept as F12 with class `design`, since which field to read is the writer's choice and needs no parent.

Checked and found sound: D9's commands are runnable by a run session.
The raw-go shell guard matches only `go test`, `go build` and `go vet` (`internal/shellguard/rows.go` `goCommandIn`), `gate.refuse_raw` is `["go test"]`, and `pattern/PATTERN-test-speed.md` lets `cmd/testtiming` run outside the gate.
`requireSameTags` pins the splice refusal.
`--no-carry`, `lym gate report --slug` and `lym gate baseline raise` exist as named.
The file-length constraint matches `pattern/PATTERN-file-length.md`.
The leanness pass found no deliberation narrative in the decision record that belongs in the support log.

```yaml
lens: walkthrough
outcome: reported
```

Task: walk each decision's mechanism end to end with one concrete case (walkthrough lens).

**Decisions walked**
- D1 (case: `fabriccore`, where an error-path single-case test sits beside its table and becomes a row): purpose met.
- D2 (case: Finalize's batch-take choice moved into `landingcore` as facts in, choice out, with `takeBatchEntries`' `stands` callback turned into a due-next read): purpose met as a method. The landing flows that would prove the core wiring are broken under D6.
- D3 (case: `gitrepo` `resolvePushDestination`'s remote pick over branch pushRemote, pushDefault and upstream, moved to a pure function over config values): purpose met. The T2 overlap is the parent's to settle; this lens does not judge it.
- D4 (case: the kept standing fake `fakePRSessions` under the PR-session tests): broken.
- D5 (case: a `landingshed` rig in `landingshed_test` copying a `hubforge` template): purpose met for the rig. It breaks for the narrowed-gate flow's start file; see D6.
- D6 (case: a batch of a leader and one joined member, landing as one prefix, through exported `Finalize`): broken. Second case, the narrowed verify gate over real `verifytree`: broken.
- D7 (case: the cap rule applied to `gitrepo`): broken. The caps for the other packages are met.
- D8 (case: `lym gate test --no-carry --tier 1 ./internal/landingshed`, then `lym gate report --slug test-cut-landing-fabric`): purpose met. The value sits at the `latest.counts.git_calls` field of a tier-1 row, beside a tier-2 `baseline.counts.git_calls` row.
- D9 (case: `pairteardown` with `-tags tier0,tier1,tier2` into a fresh `.scratch` file, so no splice): the run's purpose is met. The criterion that proves it is broken.
- D10 (case: a `landingcore` leaf test modelled on `internal/fabriccore/leaf_enforcement_test.go`): purpose met.
- D11 (case: the `fakePRSessions` row of `loom-landing.md`): broken, through D4.

**Findings**

1. BLOCKING · design · `_lym/discussion/decision-record.md` D6 (batch and narrowed-gate flows), with the D6 auto-mode assumption.
   - Summary: the `landingshed` flows cannot reach their purpose through exported API without a new stand-in. The record does not say how the flows fill the seams the purpose needs.
   - Batch case, step by step:
     - The member's entry is written through `landingqueue.Store.Join` (`internal/landingqueue/queue.go:150`), not through a writer of `landingshed`'s own.
     - The leader then only leads if `Deps.MemberDeps != nil` (`internal/landingshed/finalize_batch.go:287`; `deps.go:251`: "A nil MemberDeps takes no batch: the run lands alone").
     - `MemberDeps`' only production filler is `loomcli`'s `memberLandingDeps` (`internal/loomcli/landingdeps.go:444`). It resolves the pair, opens `fabricengine`, reads the shed seed and builds the full `landingDeps`.
     - A flow that fills `MemberDeps` with its own closure writes a stand-in of `loomcli` (`PATTERN-test-stand-ins` lines 19–20). Even when it does, `batchMember.stands` still needs the member's `TaskHead` to equal the entry's `TaskHead` (`finalize_batch.go:73`).
   - Narrowed-gate case:
     - Narrowing runs only when `ChangedPaths`, `TaskHead` and `GateNarrowingTrusted` are all non-nil (`internal/landingshed/finalize_narrowing.go:41`).
     - `GateNarrowingTrusted`'s production filler is `loomcli` (`landingdeps.go:316`).
     - The note's starting file, `verifygate_integration_test.go`, is `package landingshed`. It sets `fx.fz.deps.GateNarrowingTrusted = trusted` (line 112), which contradicts D5's external-package rule.
   - `envkit.LandingDeps`, the one shared builder the Constraints name, fills `Shuttle` with `shedfake.MergeShuttle`, which D6 bars. It also hard-codes `GateNarrowingTrusted` true, `TaskHead` "head" and a `MemberDeps` stub (`internal/testkit/envkit/envkit.go:241-249,279`).
   - The auto-mode assumption leaves "the plan confirms it against the queue writer" to Plan, and names the wrong writer.
   - Fix: decide in D6 how each flow fills `MemberDeps`, `GateNarrowingTrusted`, `ChangedPaths` and `TaskHead`, either through `loomcli`'s real wiring or through production builders `landingshed` exports. Alternatively, move these two cases to rows and say so. Name `landingqueue.Store.Join` as the writer, and drop the assumption.

2. BLOCKING · design · `_lym/discussion/decision-record.md` D4 (kept standing fakes) and D11.
   - Summary: D4 keeps `fakePRSessions`, which no longer exists. D11 would then keep its inventory row as open work.
   - Step by step:
     - The PR-session tests already run the real `shuttleengine.Runner` over `tmuxrec` at tier0 (`internal/landingshed/prreview_session_test.go:55-80`, `prSessionWorld` and `countedSessions`; `tiergate.Require(t, 0)` at line 183).
     - No `_test.go` file declares `fakePRSessions`.
     - A recorded GitHub stand-in also exists: `internal/testkit/ghrec/ghrec.go`, with the `pull-request-edit.json` recording, used by `internal/loomcli/prreview_mail_integration_test.go:241`.
     - So D4's rationale, "no LLM or GitHub stand-in that the rule admits exists yet", is false at the walk's first step.
   - Fix: drop `fakePRSessions` from D4's kept list. Have D11 mark its row (`docs/research/no-fake-other-modules/loom-landing.md:100`) as done, replaced by `tmuxrec`. Restate D4's rationale with the true bound: `ghrec` holds one recording, so `fakePullRequestAPI` stays until more are recorded.

3. MEDIUM · design · `_lym/discussion/decision-record.md` D7 (gitrepo takes no cap) and the matching Rejected-alternative bullet in `support-log.md`.
   - Summary: the stated reason is false.
   - `RequireFixtureBuilderCap` counts `internal/gitkit` calls (`internal/testkit/scankit/buildercalls.go`, which lists `internal/hubforge` and `internal/gitkit`).
   - `gitrepo`'s tests hold about 360 such call sites: `gitkit.Git` 162, `gitkit.MustRun` 137, `gitkit.RevParse` 29, `gitkit.CommitFile` 29, and others. So the helper would count them.
   - That leaves the package that D6 folds most without the regrowth guard D7's rationale gives.
   - Fix: give `gitrepo` a tier0 cap at its post-cut count, or state a true reason for exempting it.

4. MEDIUM · consistency · `_lym/discussion/decision-record.md` Acceptance criteria, the D9 bullet.
   - Summary: the criterion asks for the `redundancy: <pkg> (<n> tests)` line to be quoted "from its own D9 scratch file", but that line goes only to stderr (`cmd/testtiming/redundancy.go`, `fmt.Fprintf(os.Stderr, "redundancy: %s (%d tests)\n", ...)`).
   - The file holds `## <pkg>` and `<n> tests, wall …s, serial …s.` (`cmd/testtiming/redundancy.go:115,120`). D9 itself says stderr, so a reviewer cannot check the criterion against the file.
   - Fix: quote the stderr line from the run's output, or quote the file's `<n> tests, wall …` line.

Tool calls:
1. `finalize_batch.go` `leadsBatch` and `loomcli` `memberLandingDeps`: to see whether a nil `MemberDeps` blocks a lead, and who fills it in production. Neither was in context.
2. `cmd/testtiming` `renderPackage` and the `verifygate_integration_test.go` entry points: to see what the scratch file holds and how the narrowed-gate test reaches the gate. Neither was in context.
3. Production fillers of `GateNarrowingTrusted`, `GateRunsWhole` and `GateTiers`: to check whether the narrowed flow's seam comes from another module. Not in context.

I created no throwaway repositories.

```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each claim, bound and guarantee in the decision record, going one hop past what it cites.

**Claims attacked**
- D2: `finalize.go` stands above the file-length cap. **Held**: 1547 lines, ratchet entry 1547 (`cmd/lym/filelength_test.go:39`).
- D2: queue rules move to `landingcore`, while "a function already pure and table-tested at tier0 stays". **Broken**: the two sentences contradict each other for several queue rules (F6).
- D3: gitrepo's push error classifiers "become pure functions". **Broken**: they already are, with tier0 tests (F7).
- D4: `fakePRSessions` is a kept standing fake, and "no LLM or GitHub stand-in that the rule admits exists yet". **Broken** (F1).
- D4: "Recorded git output … PATTERN-test-stand-ins names them no stand-in". **Broken** (F3).
- D5: `go list -deps ./internal/hubforge` lists the four packages. **Held**; it lists `fabricengine` too, and that package's rig is already external.
- D5: an exported name in an internal `_test.go` file is visible to the external test package. **Held**: `internal/landingshed/export_test.go:6` uses the same idiom.
- D6: a member owned by the test process is taken into the batch "without a second Finalize". **Broken** (F4).
- D6: "a new flow sets no stand-in in `Deps.Shuttle`", with `finalize_integration_test.go` as the flows' start. **Broken** (F5).
- D7: gitrepo needs no cap because "the helper counts only `hubforge` and `gitkit` calls". **Broken** (F2).
- D8: `--no-carry` makes the call record its costs, read as `git_calls` from `package_costs`. **Partly held**: the costs are recorded only under some conditions, and the record does not say which field to read (F9).
- D9: a shared `-out` file refuses a run under another tag set. **Held** (`cmd/testtiming/splice.go:34`, `:58`; `redundancy.go:225`).
- D9: the prescribed `go run ./cmd/testtiming …` command, `tier2` tag included, is runnable. **Held**: the raw-go row matches only `go test|build|vet` (`internal/shellguard/rows.go:556-561`), and `gate.refuse_raw` is `["go test"]`.
- Acceptance criterion for D9: the `redundancy: <pkg> (<n> tests)` line is quoted "from its own D9 scratch file". **Broken** (F8).
- Constraint: a listed file that shrinks fails the ratchet test until its entry is lowered. **Held** (`pattern/PATTERN-file-length.md`, Enforcement section).
- Constraint: `envkit.LandingDeps` builds a `landingshed.Deps` for other packages' tests. **Held** (`internal/testkit/envkit/envkit.go:225`).
- D10: `fabriccore` has a leaf import test to copy. **Held** (`internal/fabriccore/leaf_enforcement_test.go`).

**Findings**

F1. BLOCKING, design, decision-record.md D4 (and D11).
D4 names `fakePRSessions` as a kept standing fake, but no test declares it.
landingshed's PR session tests already run the real `shuttleengine.Runner` over `tmuxrec` at tier0, through `prSessionWorld` and `countedSessions`.
A recorded GitHub stand-in, `ghrec`, also exists and is already used.
So D4's rationale that no admitted LLM or GitHub stand-in exists yet is false.
That false premise is what keeps `fakePullRequestAPI` and the PR, fixer and conflict paths as standing fakes.
D11 would then edit an inventory row for a fake that is already gone.
Evidence: `internal/landingshed/prreview_session_test.go:50-66` and `:183` (`tiergate.Require(t, 0)`); `internal/testkit/ghrec/ghrec.go:1-6`; `internal/loomcli/prreview_mail_integration_test.go:241-245`; `docs/research/no-fake-other-modules/loom-landing.md:100`.

F2. MEDIUM, design, decision-record.md D7 (and the support log's rejected cap for `gitrepo`).
The reason gitrepo takes no cap is false: the helper does count gitrepo's builders.
`fixtureBuilderPackages` holds `internal/gitkit`, and gitrepo's tests make about 360 `gitkit` call sites (`gitkit.Git` 162, `MustRun` 137, `RevParse` 29, `CommitFile` 29, among others).
So the one package D6 folds most heavily gets no guard against regrowth, against D7's own rationale.
Evidence: `internal/testkit/scankit/buildercalls.go` import list (`internal/hubforge`, `internal/gitkit`); grep counts over `internal/gitrepo/*_test.go`.

F3. MEDIUM, design, decision-record.md D4, last sentence.
The pattern does not name recorded git output as "no stand-in".
`PATTERN-test-stand-ins` names only a clock, a sleeper and a random or id source as not stand-ins.
It says a test never puts a recording of git in place of git.
D4's claim also covers D3's tier0 classifier rows fed with git stderr text, so their legitimacy rests on a misquote.
Evidence: `pattern/PATTERN-test-stand-ins.md:57` and `:60-70`.

F4. BLOCKING, design, decision-record.md D6 batch flow, its rationale, and the auto-mode assumption.
A live owner is not enough to get a member into the batch:
- `takeBatch` also needs `Deps.MemberDeps`, and the batch path is off when it is nil.
- The member must also pass `atEntryHead`, which reads its own `TaskHead`.
- Only `loomcli.memberLandingDeps` fills `MemberDeps` in production, building it from a real pair, `shedrun.ReadSeed` and `fabricengine.Open`.

D6 does not say how an external landingshed flow fills `MemberDeps` without a hand-written closure, which would stand in for loomcli's wiring.
The auto-mode assumption leaves this to the plan to confirm, so it is a deferred research question.
The writer is also misnamed: it is `landingqueue.Store.Join`, not "landingshed's queue writer".
Liveness is `landingqueue.Store.Live`, which falls back to `parentlock.ProcessAlive` only while `Store.Alive` is nil.
Evidence: `internal/landingshed/finalize_batch.go:53-78` and `:124-140`; `internal/landingshed/finalize_gather.go:43`; `internal/landingshed/deps.go:250-254`; `internal/loomcli/landingdeps.go:444-467`; `internal/landingqueue/queue.go:150` and `:213-224`.

F5. MEDIUM, design, decision-record.md D6, with the note that `finalize_integration_test.go` starts landingshed's flows.
`newFinalizeAt` always assigns `deps.Shuttle = shuttle`, typed `*shedfake.MergeShuttle`.
Even a nil pointer there is a non-nil interface, so any flow built on it sets a stand-in in `Deps.Shuttle`.
`newFinalizeAt` also builds on `NewTestDeps` (`newTestDeps`), whose git closures and always-alive `parentlock.Store` are stand-ins D4 removes.
So a flow started from that file breaks D4's rule that no new test uses a removed stand-in.
The record does not say the flows need a different Deps builder.
Evidence: `internal/landingshed/finalize_integration_test.go:118-130`; `internal/landingshed/export_test.go:5-6`; `docs/research/no-fake-other-modules/loom-landing.md` row for `newTestDeps` in `publish_test.go`.

F6. LOW, consistency, decision-record.md D2.
The queue family "leader, batch take, late arrival" is listed to move.
But `takeBatchEntries`, `memberStands` and `judgeBatchGate` are already pure and tier0-tested in `finalize_batch_test.go`.
`decideQueueAction` (`finalize_queue_test.go`) and `joiningRun` (`finalize_join_test.go`) are too.
The record's sentence that such a function "stays where it is" then contradicts the move list for them.
Evidence: `internal/landingshed/finalize_batch.go:87`, `:53`, `:171`; `internal/landingshed/finalize_queue.go:148`; `internal/landingshed/finalize_join.go:203`; `internal/landingshed/finalize_batch_test.go:26`.

F7. LOW, consistency, decision-record.md D3 gitrepo bullet (and the support log's line that these are "proved only through git").
`mapPlainPushError`, `leasedPushError` and `lastLineHolding` are already pure functions.
`pushretry_test.go` is already tier0.
So "become pure functions" is partly false for the classifiers.
Evidence: `internal/gitrepo/push.go:311`, `:349`, `:461`; `internal/gitrepo/pushretry_test.go:21`.

F8. MEDIUM, consistency, decision-record.md, the acceptance criterion for D9.
`runRedundancy` prints the `redundancy: <pkg> (<n> tests)` line to stderr and does not write it into the `-out` report.
So "quotes … line from its own D9 scratch file" cannot be met or checked after the fact.
D9 itself correctly calls it a stderr line.
Evidence: `cmd/testtiming/redundancy.go`, `fmt.Fprintf(os.Stderr, "redundancy: %s (%d tests)\n", …)` in the target loop.

F9. LOW, decision, decision-record.md D8 (unpinned tool fact).
Each `package_costs` row holds both `baseline.counts.git_calls` (tier2-only baselines today) and `latest.counts.git_calls`.
D8 does not say to read `latest`.
A run records costs only while the ratchet is on, outside a guard step, and for a package that passed.
So a "before" call whose package fails records no figure.
None of this is pinned in the record.
Evidence: `internal/gatecli/report.go:507-516`; `internal/gatecli/ratchet.go:223-237`.

Tool calls:
1. `loomcli` `memberLandingDeps` and the `landingqueue.Store` builds: the production filler of `MemberDeps` was one hop past the manifest.
2. `newFinalizeAt` in `finalize_integration_test.go`: the flows' starting builder was not read before.
3. Tier0 tests of the already-pure queue and push rules, plus where `PackageCosts` is written: the existing coverage of the moved rules and the cost-record condition were not in context.
4. `landingshed.NewTestDeps` definition: it returned nothing, because the name is a var alias.
5. `ratchet.go` `checkCosts`: the condition under which a run records package costs.
6. `NewTestDeps` export and `newTestDeps` body: this confirmed the alias in `export_test.go`.

I created no throwaway repository.

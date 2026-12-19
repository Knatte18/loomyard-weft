---
format: 5
approved: true
language: go
---

# Plan: test-cut-webster

Cut the tests of `internal/websterengine` and `internal/webstercli` the way the fabric engine's were cut, with no change to any webster verb's behaviour.
The rules that tests prove today through git, a hub, `fakeGit` or a `planindex` fake move into the new leaf package `internal/webstercore`, each with one tier0 table.
Each package then gets one shared rig and a few broad tier1 flows over real git, and one cut card per package deletes the narrow tests the redundancy report names and a kept row or flow covers.
A last card caps each package's fixture builder calls and takes the after figures.

## Card Index

1 — core-leaf — create internal/webstercore with its leaf scan, its way-forward renderer and its leaf-packages section
2 — reset-rules — move the reset's refusals and target choice into webstercore
3 — merge-rules — move parent-merge rejection, report-head reconcile, fix-commit rejection and the mid-merge refusal into webstercore
4 — audit-rules — move audit acceptance and the records-side evidence into webstercore
5 — verify-gate-rules — move the verify gate's arrival, rerun, routing, takeover and pass-record choices into webstercore
6 — record-outcome-rules — move record-batch's post-batch and secret-path outcomes into webstercore
7 — run-level-rules — move the run level's outcomes after the Master spawn into webstercore
8 — classify-rebaseline-rules — move violation classification and the begun-card rebaseline rule into webstercore
9 — cli-reset-rules — move the CLI's reset mode and records-push choices into webstercore
10 — cli-outcome-rules — move the CLI's sync, recover-batch, validate-scope and pause outcomes into webstercore
11 — engine-rig — add websterengine's one shared rig over a hub template
12 — engine-bracket-flow — add the engine's begin, re-check and accept-audit flow over real git
13 — engine-verify-flow — add the engine's verify-gate flow over real git
14 — engine-reset-flow — add the engine's reset and archive flow over real git
15 — engine-cut — delete websterengine's narrow tests and fakes from the redundancy report
16 — cli-rig — add webstercli's one shared rig over a hub template
17 — cli-bracket-flow — add the CLI's bracket-verbs flow through the cobra verbs
18 — cli-reset-flow — add the CLI's reset flow, host run included
19 — cli-wiring-flow — add the CLI's wiring and pre-run flow
20 — cli-verify-flow — fold the verify verb's tests and the parity test onto the CLI rig
21 — cli-cut — delete webstercli's narrow tests from the redundancy report
22 — builder-caps-and-figures — cap both packages' fixture builder calls and take the after figures

## Shared Decisions

- **Batches.** Cards 1 to 10 build the core, the engine's rule moves first, as the record's notes ask.
  Cards 11 to 15 cut the engine and cards 16 to 21 cut the CLI, and the two runs may run in parallel.
  They share no file but the stand-in inventory, its preamble and its index entry, and the CLI cut runs after the engine cut only for those files.
- **Lower packages keep their rules.** `runplan.CheckSuspectPaths`, `runplan.RunEvidenceBases`, `runplan.CheckRecoveredSuspects` and `runplan.PostBatchChecks` are `internal/runplan`'s,
  a lower package `internal/weaverengine` shares, so they stay there with `planindex`, `verifytree`, `gateslot` and `fabriccore` (Scope's Out list).
  Cards 4 and 6 move only `websterengine`'s reading of what they return; the flows of cards 12 and 13 and the kept `recordbatch_git_test.go` and `recoverbatch_git_test.go` reach those rules over real git.
- **Core shape (D1).** Every core input is a struct of plain facts in `webstercore`'s own types; a fact read later is a pointer or a flag that stays unset until read,
  and the core's step answers which read is due next, so each verb reads no more than before and in the same order.
  Every refusal or way forward moved keeps its words, rendered through `webstercore.WayForwardSteps`; rows assert kinds, choices and the verb a way forward names, never whole texts (D7).
- **Standing fakes (D3, D5, D6).** Kept as they are: `TestRun_RefusesBeforeSpawn` on `newRunFixture`; `recordbatch_git_test.go`, `recoverbatch_git_test.go` and `TestParentMergeBetweenForkCommitAndRecordBatch`;
  `TestAcceptPendingAudit_ContractFiles`; `TestRebaseline_AfterRecordBatchBoundBegunCard_Regression330` and `TestLoadRunWrites`; the CLI's `TestBatchVerbs_RefuseUnderAPause`, moved onto the rig; the CLI's `TestRecordBatchCmd_Envelope`, `TestRecordBatchCmd_SecretPaths`, fix-plan and fix-verify tests and recover-batch's spawn and attach tests;
  and any other existing test on a stand-in D3 names whose rule no row or flow holds. No new test uses one.
- **Redundancy runs.** Every run is `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package>[,./<package>...] -out .scratch/test-redundancy-test-cut-webster.md`,
  with `tier2` added when a measured package holds tier2 tests, as `webstercli` does (the parent's per-task redundancy decision).
  The file is not committed and no card edits `docs/benchmarks/test-redundancy.md`; the stderr line `redundancy: <pkg> (<n> tests)` and the candidate list are the evidence.
  That decision replaces D11's committed rewrite, and the answerer's criterion decision replaces the criterion on `docs/benchmarks/test-redundancy.md`'s sections:
  the change description quotes each of the three packages' `redundancy: <pkg> (<n> tests)` line from the uncommitted `.scratch` report and names its candidate list.
- **Config in new flows.** Every new flow writes `gate.yaml` and `fabric.yaml` through `configengine.Set` over the module's template and edits no byte of either (the arbiter's configengine.Set decision).
- **Ratchet.** Cards 6 and 7 each shorten a file above the cap, `recoverbatch.go` and `runlevel.go`, and lower its entry in `cmd/lym#fileLengthRatchet` to the length they leave.
  Card 15 does the same for either file when its deletions shorten it.
- **D9 before figures**, measured on the unchanged tree at base `215fa5d7b`, before any card edits a test.
  Test lines and top-level tests are from `wc -l` and `grep '^func Test'` over each package's `*_test.go`, `TestMain` left out.
  The git calls are each package's tier1 `latest.git_calls` in `lym gate report --slug test-cut-webster`'s `package_costs`, read right after its own `lym gate test --no-carry --tier 1 <package>` call:

  | Package | Test lines | Top-level tests | tier1 git calls | Call | Tests run | Start |
  |---|---|---|---|---|---|---|
  | `websterengine` | 26262 | 224 | 1870 | `1797693200801601874-962594` | 1377 | `2026-12-19T16:13:22+01:00` |
  | `webstercli` | 8853 | 96 | 2149 | `1797693242807013384-975464` | 274 passed, 6 skipped | `2026-12-19T16:14:04+01:00` |

  Each row's `latest.measured` falls in the second its call started; both calls ran on the farm host `septim`.
  The farm skipped `webstercli`'s `TestResetForTent_MovesOnlyTheOwnBranch` for want of the Landlock ABI and ran it on this machine, so the `webstercli` figure is `septim`'s record without that test's git calls.
  Card 22 takes the after figures the same way, and `internal/webstercore`'s after figures alone.
- **Size goal.** The record sets no line target; cards 15 and 21 each leave their package below its before lines and top-level tests, counting what cards 11 to 14 and 16 to 20 add.
- **tier0 budget.** New tier0 tests add about 1.6 seconds to one tier0 run: under 0.2 for card 1, under 0.1 for each of the nine rule tables of cards 2 to 10, and under 0.5 for card 22's two scans.

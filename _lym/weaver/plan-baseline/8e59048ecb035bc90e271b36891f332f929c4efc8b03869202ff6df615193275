---
format: 5
approved: true
language: go
---

# Plan: test-cut-cli-misc

Cut the tests of `cmd/lym`, `internal/driftengine`, `lymnet/farmserve`, `internal/orchengine`, `internal/orchcli` and `internal/beamcli` to table tests of pure rules and a few broad flows, following the fabric engine's cut.
Each package gets its rig first, then the rules that move into pure functions with one `tier0` table each, then its broad flows, then one cut card that deletes the narrow tests the redundancy report names and D5's criteria admit.
`cmd/lym` only folds its root wiring tests (D1, D6), and `internal/orchengine` only folds (D1).

## Card Index

1 — cmd-wiring-table — fold cmd/lym's root wiring tests into one tier0 table in main_test.go, after the package's redundancy run
2 — drift-rig — make commitstore_test.go and capturerig_test.go driftengine's tier0 and tier1 rig
3 — drift-step-rules — move the capture's backup numbering into a pure function and table the step-dir rule
4 — drift-verify-table — make TestDriftVerify a table of its cases, near-twins merged
5 — drift-capture-compare-flows — make TestRunCapture and TestRunCompare the tier1 capture and compare flows
6 — drift-cut — delete driftengine's narrow tests from the redundancy report and fold the rig's duplicates
7 — farm-rig — move farmserve's connect-and-lease helpers into rig_test.go and its run-lease helpers into rig_linux_test.go
8 — farm-update-rules — move the update begin, release re-judge and kept-off end choices into pure functions with one table
9 — farm-provision-rule — move a provision start's refusals into a pure function, its rows in the existing provision test
10 — farm-root-rules — move the RAM root's grant, trim-first or busy choice into pure functions, rows in TestScheduler
11 — farm-exit-codes — move the serve, handoff and probe exit-code mapping into pure functions with one table
12 — farm-serve-flow — add farmserve's tier0 serve flow over a pipe dial
13 — farm-run-session-flow — fold the listener socket tests into TestRunSession, the tier1 run-session flow
14 — farm-cited-tests — trim each cited farmserve test to one case per cited clause
15 — farm-cut — delete farmserve's narrow tests by D5's criteria and trim the uncited substrate tests
16 — orch-rig — fold orchengine's narrower watcher environments into watchEnv as options
17 — orch-trigger-table — fold the watcher's one-case trigger tests into one table
18 — orch-cycle-flow — add the watcher's tier0 clear, compact and requested cycle flow
19 — orch-restart-flow — add the watcher's tier0 restart flow
20 — orch-cut — delete orchengine's narrow tests from the redundancy report and the rig's wrappers
21 — orchcli-rigs — give orchcli one tier0 harness and one tier1 rig
22 — orchcli-rules — move the own-hold step, remote-control strand and notifier hub choices into pure functions with one table
23 — orchcli-start-flow — add orchcli's tier0 start flow: a fresh start, a resume and a refusal
24 — orchcli-beam-flows — make the beam up and down and the push notifier orchcli's tier1 flows
25 — orchcli-cut — delete orchcli's narrow tests from the redundancy report
26 — beam-rig — make hubtemplates_integration_test.go beamcli's tier1 rig
27 — beam-dobby-rules — move the dobby's intake, leftover, owner-archive, hub-stop and status rules into pure functions with one table
28 — beam-land-rules — move the landing seams' held slugs, parent-unmerged and push-beam refusals into pure functions with one table
29 — beam-cli-flow — fold the four verb refusal files into one tier1 CLI flow
30 — beam-tick-flow — add beamcli's tier1 dobby tick flow
31 — beam-deps-flow — add beamcli's tier1 landing deps flow
32 — beam-teardown-flow — add beamcli's tier1 teardown flow for leftover pairs and owner archives
33 — beam-cut — delete beamcli's narrow tests from the redundancy report, then take D7's after figures

## Shared Decisions

- **Deletion by report.**
  As the parent and the arbiter recorded, the narrow tests go through one cut card per package (cards 1, 6, 15, 20, 25 and 33), never one card per test.
  Every redundancy run is the parent's latest recorded spelling: `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package> -out .scratch/test-redundancy-test-cut-cli-misc.md`, from the repository root before any card deletes a test of the package.
  Flow cards delete tests ahead of their package's cut card, so the run is the first step of card 1 for `cmd/lym` and of each package's rig card, 2, 16, 21 and 26, for the others; each cut card works from that before-cut report.
  None of the six packages holds a `tier2` test (each exploration grep found no `tiergate.Require(t, 2)`), so no run adds `tier2` to the tags.
  Each run splices its package into the one uncommitted scratch report; its evidence is the stderr line `redundancy: <pkg> (<n> tests)` and the report's candidate list.
  A listed test is a candidate only: D5's Deleted criteria decide, and no test D5's Kept list, D6's guards, a scanner self-test, a guard rule table or a stand-in contract test keeps is deleted.
  `lymnet/farmserve` runs no command, since `lymnet/go.mod` makes it its own module without `cmd/testtiming`; card 15 deletes by D5's criteria alone.
- **Reading of D2.**
  A family whose rule has a test only at a higher tier, through a spawned process or a real hub, gets a new `tier0` table, since D2 moves the rule out of exactly that flow; the flow keeps one row of wiring.
  Where a `tier0` test already tests the rule, the rows join it (cards 8, 9 and 10, and card 22's remote-control strand).
  Families D2 names whose decision is already pure, or is a lower package's answer, move no function and only their tests fold (D2's already-pure clause, D5):
  `internal/driftengine`'s step-dir resolution (`gateslot.ResolveCommandDir`, with `missingDirRefusal` pure);
  `internal/orchcli`'s start refusal (`refuseNonPrime`, `beamUpRefusal`), launch arguments (`orchCLI.orchSpec`), runs window title (`runsWindowTitleOf`), halt autonomy carry (`StampAutonomy`, given `tier0` rows in card 22) and parent orch strand choice (`orchroute`);
  `internal/beamcli`'s root-hold reading of a beam with no owner (`boardengine`'s `Effective`);
  `lymnet/farmserve`'s refused-build bound (`updateRecord.refuseRelease`), trim choice (`chooseTrim`) and own-user needs (`ownUserNeeds`, `ownUserRefusal`).
  Each card names its case.
  For the three lower-package families (drift's configured-dir resolution, orchcli's parent orch strand, beamcli's root-hold reading), the parent's recorded decision "D2 moves no function for the configured-dir, parent-orch and root-hold families" narrows D2 and its acceptance criterion: they move no function and gain no D2 table, and their tests fold under D5, each keeping a wiring row at the caller.
- **No change of behaviour.**
  A moved function holds no wait, sleep, lock or spawn and assigns no deps field; a caller that reads in steps calls it after each read with the facts read so far, so it reads nothing it did not read before.
  Every moved rule goes into a new production file of its package, each well under the 1000-line cap.
- **Ratchet and guard lists (D8).**
  Of the ratchet-listed files, only `internal/beamcli/dobbydeps.go` shrinks, in card 27, which lowers its entry in `cmd/lym#fileLengthRatchet`; `internal/driftengine/verify.go`, `internal/orchcli/start.go` and `internal/orchengine/watcher.go` are not changed.
  No file `cmd/lym/daemonwakeups_test.go` lists is renamed or changed.
  No guard allowlist is keyed on a test file of the six packages.
- **Kept by citation (D5).**
  The six packages' tests a `pattern/` background, `PATTERN.md`, a `contracts/` file or a `doc.go` cites are `lymnet/farmserve`'s eleven named in card 15, `TestContract_TheRealSystemctlAnswersAsRecorded`, and `internal/beamcli`'s `TestOverviewAutonomyTable_MatchesTheRenderer`; every `//lym:guard` test of `cmd/lym` stays with its markers (D6).
  `cmd/lym`'s cited tests outside the guard set stay too: `TestBrowserServer_OnlyTheHubViewStartsOne`, `TestFarmLanguageFacts_MatchTheShippedTable`, and the stand-in contract tests `TestFarmJobs_TheStandInAnswersAsTheGateDoes`, `TestHubFacts_TheStandInAnswersAsTheReaderDoes` and `TestMachineMail_TheStandInAnswersAsTheCarrierDoes` (D6).
- **D7 before figures**, measured on the unchanged tree at base `ffbdc9460`.
  Lines and counts are from `wc -l` and `grep '^func Test'` over each package's `*_test.go`, `TestMain` left out.
  The costs come from the passing call `lym gate test --wait --tier 1 --no-carry --host local` over the six packages, `call_id` `1797693615426816743-1103435`, host `neve`, started `2026-12-19T16:20:15+01:00`, each package's `latest.measured` at `2026-12-19T16:20:15.46+01:00`:

  | Package | Test lines | Top-level tests | `tier1` git calls | `tier1` processes |
  |---|---|---|---|---|
  | `cmd/lym` | 11782 | 112 | 568 | 582 |
  | `internal/driftengine` | 11144 | 48 | 0 | 0 |
  | `lymnet/farmserve` | 10334 | 94 | no row | no row |
  | `internal/orchengine` | 8102 | 142 | 0 | 0 |
  | `internal/orchcli` | 7502 | 80 | 883 | 885 |
  | `internal/beamcli` | 8027 | 75 | 1856 | 1857 |

  `lymnet/farmserve`'s test binary prints no cost line, so it has no `tier: 1` row.
  `internal/orchengine` holds no `tier1` test, yet the call started its binary and its row reads zero git calls and processes; the change description states `internal/orchengine` as having no `tier1` cost, as D7 asks, and notes that its row reads zero.
  Card 33 takes the after figures the same way, after the last change.
- **Aggregate goal (D1).**
  Each package ends with no more test lines and top-level tests than its before figures, and each but `cmd/lym` with fewer test lines.
  The cards that add top-level tests add few: card 1 adds one and deletes twelve files' and tests' worth; card 3 adds one; card 11 adds one; cards 17 to 19 add three and card 17 deletes eleven; cards 22 and 23 add two; cards 27 to 32 add six and delete nineteen.
  Each cut card leaves its package under the before figures, counting those additions; the tests the cards keep by name are those listed above and on each cut card.
  The line budget of each package follows.
  The added figures are estimates of code not yet written; each cut card measures with `wc -l` before and after it deletes.
  `cmd/lym`'s one cut card, card 1, removes about 915 lines, of which about 350 come back as helpers, and its table stays under 550.

  | Package | Cut card | Net lines the earlier cards add | Lines the cut card removes, at least |
  |---|---|---|---|
  | `internal/driftengine` | 6 | 120 | 300 |
  | `lymnet/farmserve` | 15 | 380 | 500 |
  | `internal/orchengine` | 20 | 340 | 500 |
  | `internal/orchcli` | 25 | 190 | 400 |
  | `internal/beamcli` | 33 | 390 fewer | 100 |

- **tier0 budget.**
  New and widened `tier0` tests add about twelve seconds to one `tier0` run, before the deletions they let go: card 1 three, card 4 four, card 12 two, card 23 one, cards 17 to 19 0.9, and under 0.1 for each rule table of cards 3, 8, 9, 10, 11, 22, 27 and 28.
- **Board note.**
  Card 6 files the record's note for `internal/driftcli` in the `test-cut` project as a note, never a task.

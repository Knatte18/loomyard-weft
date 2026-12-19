---
format: 5
approved: true
language: go
---

# Plan: test-cut-shuttle

Cut the tests of `internal/shuttleengine/` and its engine subpackages to table tests of pure rules and a few broad flows, following the fabric engine's cut.
Each package gets its rig first, then the rules that move into pure functions with one `tier0` table each, then its broad flows, then one cut card that deletes the narrow tests the redundancy report names and a kept row or flow covers.
`internal/shuttleengine/bashlookup` holds two table tests of two behaviours and stays as it is (D1), so no card touches it.

## Card Index

1 — root-rig — make fakes_test.go and fixture_test.go the root package's one rig, with a hider of every capability
2 — root-gate-rules — move the gate boundary step, entry state and recheck rules out of wait.go into pure functions with one table
3 — root-turn-end-rule — move expiredTurnEnd's gated, ungated or held choice into a pure function with one table
4 — root-limit-rule — move the usage-limit action mapping out of accountrelaunch.go into pure functions with one table
5 — root-session-flow — add the tier0 flow that starts a session, sends, waits, reads its state and stops
6 — root-gated-flow — add the tier0 flow through a re-prompt and a pass, then attaches to a finished and a respawning run
7 — root-usage-limit-flow — add the tier0 flow that holds at a usage limit, switches or waits it out, and sends again
8 — root-startup-flow — add the tier0 flow over a trust prompt, a ready start and a start that dies
9 — root-cut — delete the root package's narrow tests from the redundancy report and fold the rig's wrappers
10 — claude-rig — move claudeengine's transcript, hook-payload and pane line builders into one file
11 — claude-slice-rule — move claudeengine's read-slice rule into a pure function with one table
12 — claude-prepare-flow — widen TestPrepare_WritesArtifactsAndReturnsConsistentLaunch into claudeengine's tier0 Prepare flow
13 — claude-hook-table — replace claudeengine's tier1 hook, plugin-hook, status-line and env-file tests with one table
14 — claude-cut — delete claudeengine's narrow tests from the redundancy report, the corpus covering the parsers
15 — codex-rig — make fixture_test.go codexengine's one rig
16 — codex-slice-rule — move codexengine's read-slice rule into a pure function with one table
17 — codex-sandbox-rule — split the sandbox probe's exit mapping from its exec, with a tier0 table and a three-row exec test
18 — codex-prepare-flow — widen TestPrepare_Launch into codexengine's tier0 Prepare flow
19 — codex-hook-table — replace codexengine's tier1 guard and hook run tests with one table
20 — codex-cut — delete codexengine's narrow tests from the redundancy report, then take D7's after figures

## Shared Decisions

- **Deletion by report.**
  As the parent recorded, the narrow tests go through one cut card per package, cards 9, 14 and 20, working from the redundancy report of `cmd/testtiming`, never one card per test.
  The cards run it as `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package> -out .scratch/test-redundancy-test-cut-shuttle.md`, as the parent's latest recorded command gives.
  Each run's evidence is its stderr line `redundancy: <pkg> (<n> tests)` and the report's candidate table,
  both recorded in the change description before the next run of that package overwrites its section.
  The earlier recorded spelling `-tags integration,tmux` names no tier, and `cmd/testtiming`'s `tierSelection` then selects `tier0` alone,
  so every `tier1` test would land in the report's "no coverage" list and the report could not judge the `tier1` cut.
  The four packages hold no `tier2` test, so `tier0,tier1` covers every test they hold and starts no tmux server.
  The report goes under `.scratch`, since `docs/benchmarks/test-redundancy.md` stays as it is (D8), and it is not committed.
  A listed candidate deleted for a rule a kept row or flow holds goes only when every test its `Covering tests` column names
  stays after the cut,
  and any other deletion names the staying test or row that reaches the same branch, or why it guards nothing.
  The report run after the cut prints no covered blocks and cannot show lost coverage;
  it is recorded evidence only.
- **Completion-signal sites stay (D3).**
  No new production file is one of the six files `completionsignal_enforcement_test.go` scans, and no function in a new file returns a negative verdict, a verdict sentinel, an error or an `Errorf`.
  Every counted return and `allOutputFilesExist` call stays at its site; the enforcement test stays unedited.
- **Ratchet.**
  Cards 2 and 3 each shrink `wait.go` and lower its entry in `cmd/lym/filelength_test.go` to the length the card leaves; `run.go` and `send.go` are not touched.
- **D7 before figures**, measured on the unchanged tree at base `215fa5d7b`.
  Lines and counts are from `wc -l` and `grep '^func Test'` over each package's `*_test.go`, `TestMain` left out.
  The costs come from the passing call `lym gate test --tier 1 --no-carry --host local` over the four packages, `call_id` `1797692454523802963-722707`, host `neve`, started `2026-12-19T16:00:54+01:00`, each package's `latest` measured in that second:

  | Package | Test lines | Top-level tests | `tier1` git calls | `tier1` processes |
  |---|---|---|---|---|
  | `shuttleengine` | 32701 | 277 | 0 | 0 |
  | `shuttleengine/claudeengine` | 18657 | 213 | 0 | 82 |
  | `shuttleengine/codexengine` | 4808 | 63 | 0 | 26 |
  | `shuttleengine/bashlookup` | 165 | 2 | 0 | 0 |

  Card 20 takes the after figures the same way, after the last change.
- **Aggregate goal (D1).**
  Each of the three cut packages ends below its before lines and top-level tests.
  The cards that add tests add few: cards 2 to 8 add seven root tests, cards 11 to 13 add two `claudeengine` tests and delete eleven, cards 16 to 19 add three `codexengine` tests and delete six.
  Cards 9, 14 and 20 carry the cut, each to this bar against the table above, counting those additions:
  - Card 9: `shuttleengine` ends below 32701 test lines and below 277 top-level tests,
    so it deletes at least eight tests to offset the seven added, plus the lines cards 1 to 8 add.
    Its planned candidates are the tests card 3 names and the gate tests of `gate_terminal_test.go` and `gate_list_test.go` that card 2 names, each judged by the report.
  - Card 14: `claudeengine` ends below 18657 test lines and 213 top-level tests.
    Cards 11 to 13 already leave it nine tests fewer,
    and card 13 deletes three files of 309 lines and the eight tests of `hookcmd_integration_test.go`.
  - Card 20: `codexengine` ends below 4808 test lines and 63 top-level tests.
    Cards 16 to 19 already leave it three tests fewer, and card 19 deletes two files of 384 lines.

  The tests the cards keep by name are those D6 lists, named on each cut card.
- **tier0 budget.**
  New and widened `tier0` tests add about five seconds to one `tier0` run: about one second for each of the four root flows, 0.2 for each of the two widened Prepare flows, and under 0.1 for each rule table.

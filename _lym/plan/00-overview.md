---
format: 5
approved: false
language: go
---

# Plan: Replace board, creel and Slack narrow tests with broad flows

Cut the test code of `internal/boardengine` with `boardtest`, `internal/boardcli`, `internal/creelengine`, `internal/creelcli` and `internal/slackengine` the way `internal/fabricengine` was cut.
Each rule a test proves through a running loop, a real hub or git becomes an unexported pure function in its own package with a tier0 table;
each package gets one shared rig and a few broad flows;
and one card per package deletes the narrow tests the redundancy report lists and a kept row or flow covers.
The first card takes the before figures ahead of its own edit, and the last card takes the after figures and sets the builder caps.

## Card Index

1 — boardengine-hold-judgement — take the before figures, then move WriteHold's standing and repeat judgement into a pure function with a table
2 — boardengine-sync-rules — move sync's progress rule and owed-push equality check into pure functions with a table
3 — boardengine-table-folds — add the by-entry merge row the dropped Bolt-replay case needs to TestFabricReplay
4 — boardengine-sync-flow — add the boardengine rig and one sync flow replacing TestSync_Scenario and boardtest's TestSync
5 — boardengine-writer-flow — one concurrent-writer flow over the owner, hold and registry writers with the skip-git row
6 — boardengine-push-replay-flow — one push and replay flow over the status, push-replay and Bolt-replay tests with the skip-push row
7 — boardengine-reconcile-flow — one origin-reconcile flow over the ended-set and reconcile tests
8 — boardengine-verb-families — one tier0 test per verb family the store and the Board facade both test
9 — boardengine-cut — delete boardengine's report-listed narrow tests and unused helpers
10 — boardcli-run-settings-rule — move the run-settings caller refusals into a pure judge with a table
11 — boardcli-intake-rules — move intake's listing filter, import close step and close refusals into pure functions with a table
12 — boardcli-intake-flow — one table-driven intake verb flow and the PATTERN holder line repointed to it
13 — boardcli-cut — cut TestCLI and TestTriageStart to their CLI-owned steps and delete report-listed tests
14 — creelengine-tenting-rules — move the tented send, Slack budget and sender judgements into pure functions with a table
15 — creelengine-delivery-action — move the per-strand delivery action into a pure function with a table
16 — creelengine-mail-rules — move the hold and interrupt refusals into pure functions, fold the pure body checks into a new file and lower the verbs.go ratchet
17 — creelengine-rig — one shared rig file for the store and daemon builders
18 — creelengine-cut — delete creelengine's report-listed narrow tests and cases, keeping the PATTERN-named holders
19 — creelcli-shared-hub — one rig over a caller's hub and TestCreelCLI's steps placed on a shared hub as D5 says
20 — creelcli-cut — delete creelcli's report-listed tests and subtests, keeping the broker smoke test's behaviours
21 — slackengine-folds — tables for loopWait and the mention-due rule, and the PruneThreads floor row
22 — slackengine-retry-rules — move the retry window, owed-read, refusal cap and retention rules into pure functions with a table
23 — slackengine-relay-rules — move the relay's lock wait, first-read and channel-ensure rules into pure functions with a table
24 — slackengine-rig — one shared rig file replacing the per-loop harnesses
25 — slackengine-cut — delete slackengine's report-listed subtests and its re-checks of creel's values
26 — builder-caps — the three builder call caps, and the after figures and rule map in the change description

## Shared Decisions

### Decision: deletion-by-report

- **Decision:** Each package's narrow tests are deleted in one `Custom` card per package (cards 9, 13, 18, 20 and 25), from the list the redundancy report prints.
  Every report run is `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package>[,./<package>...] -out .scratch/test-redundancy-test-cut-board-creel-slack.md`,
  with `tier2` added to the tags when a measured package holds tier2 tests, which of these packages only `internal/creelcli` does.
  The file is not committed, and `docs/benchmarks/test-redundancy.md` is not regenerated.
  The evidence is the run's stderr line `redundancy: <pkg> (<n> tests)` and the report's candidate list.
  The other cards plan only the core rows and the broad flows, and delete only the tests a flow they create merges.
  A deleted test's rule sits in a kept row or flow first; a case that broke before or guards lost data, corrupt records or run state keeps a row.
  The report's second run, after the deletions, proves no deleted test was a rule's only holder;
  when it shows one was, the card restores that test, or adds its rule as a row of a kept table or flow, before its commit, and runs the report again.
- **Rationale:** the parent's two added decisions of 2026-12-19, and D6.
- **Applies to:** cards 9, 13, 18, 20 and 25

### Decision: rules-stay-in-their-package

- **Decision:** Each moved rule is an unexported pure function in the package and, but for card 16's `mailrules.go`, the file that holds it today, with its table in an internal test file of that package at tier0 and literal expected values.
  Where the rule turns on reads made one after another, its result names the read due next, so the code reads no more and in the same order (D2).
  No exported API changes, bar card 5's test-only `SetHoldSetterBeforePush` in `export_test.go`, so `internal/slackcli` and every other importer need no edit.
  No moved rule holds a wait, so no file joins `unboundedWaitFiles` and `pattern/PATTERN-daemon-wakeups.md` does not change.
  A helper that holds no decision, such as `creelengine.IsDaemonRefusal` or a write that only records a hold, is tested through the flow that uses it (D1's bound).
- **Rationale:** D1 to D3; PATTERN-loom-core's Goto guards exception.
- **Applies to:** cards 1, 2, 10, 11, 14, 15, 16, 22 and 23

### Decision: live-pattern-holders

- **Decision:** Every test a PATTERN background names as a holder keeps its name, except the two intake tests `pattern/PATTERN-tent-exits.md:72` names, whose line card 12 repoints to `TestIntakeFlow`.
  The overview lines of `PATTERN.md` do not change, so the plan declares no PATTERN entry change.
- **Rationale:** D9.
- **Applies to:** cards 12, 18 and 20

### Decision: figures-and-map

- **Decision:** `.scratch/test-cut-figures.md` holds D8's before figures, which card 1 takes before its own edit, the rule map each flow and cut card appends to, and the after figures card 26 takes.
  `.scratch` is the task's own scratch link, kept across the task's sessions.
  Each flow and cut card also writes the rule-map lines it adds into its own commit message body,
  and card 26's commit message body carries the before and after figures and the whole rule map, so the change description states them from the branch's commits.
- **Rationale:** D8: the before figures come from the tree before its first test edit and the after figures from the final tip.
- **Applies to:** cards 1, 4 to 9, 12, 13, 18, 20, 25 and 26

### Decision: tier0-budget

- **Decision:** The new and widened tier0 tests add about 3 seconds to one tier0 run together, within the plan's 60-second budget:
  cards 1, 2, 3, 10, 11, 14, 15, 16, 22 and 23 about 0.1 each, card 21 about 0.2, card 8 at most 0.3, card 12 none, and card 26 about 1.5.
- **Rationale:** the hub's plan tier0 budget.
- **Applies to:** all cards

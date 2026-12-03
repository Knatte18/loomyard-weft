```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points and the added decision entry of the board entry.

**Decisions**
- G1: the autonomy button. It shows `beam.autonomy`, steps off → on → full → off on a click, and writes through `lym config beam` so the change is committed.
- G2: the cut of the `internal/reedengine` tests. Narrow real-process tests become broad flow tests, and corner rules move into a pure part tested by tier-0 rows. The package is timed three runs before and three after, and its `package_budget_exempt` row is lowered or removed and reported to the orch.
- G3: the same cut applied to `internal/reedcli`.
- A1 (added after Discussion): the timing runs at tier 2 with `--host local --no-carry -count=1`. The before runs are on `8808bc6de`, with three after, at most one rerun per package and side, and one check run after.

**Per change**
- C1, the autonomy toggle: `beamcli/autonomytoggle.go`, `cli.go`, `doc.go`; `reedengine/bar.go`, `bindings.go`, `panebin.go`, the `slacktoggle.go` doc; and commit `7ec7a097a`, the lymcwd fix. Traces to G1.
- C2, the pin counts, recorder scripts and bindings-argv arity in `attach_test.go`, `windowsize_test.go`, `bindings_test.go`, `bar_test.go`, `autonomytoggle_test.go` and the `bindings_integration_test.go` recorder scripts. Forced by C1.
- C3, the injectable boot and probe polls: `lock.go`, `lifecycle.go:539`, `probe.go:135`, `socketfile.go:69-78`, plus `shortenWaits`, the 20 ms `waitUntil` and the `forceKillReapTimeout` cut. Traces to G2. It serves the package's time and the budget row, and PATTERN-test-speed requires that "no test waits out a production duration".
- C4, the `reedengine` test moves and merges (attach, bindings, endsession, follow, generation, listreconcile, namerepair, serverpanes, switch, tmuxconf, windowtarget, revive parallelism). Traces to G2.
- C5, the `reedcli` merges (teardown, lifecycle, Selvage, warm path, watchdog waits, reap sleep, placement/retile, end-pair-processes, the `add --if-absent` refusal moved to tier 0). Traces to G3.
- No change in the diff lacks a decision.

**Per decision**
- G1: built by C1, with C2 forced.
- G2: built by C3 and C4. The "pure part" clause is only partly built (finding 1). The measurement and budget-row clauses live outside the diff; the change description reports them (findings 2–4).
- G3: built by C5. Its measurement is as for G2.
- A1: the runs are reported in `_lym/landing/summary.md`, which departs from the entry (findings 2 and 3).

**Findings**

1. MEDIUM · scope · `internal/reedengine/*_test.go` (tier-0 rows added in `attach_test.go`, `listreconcile_test.go`, `namerepair_test.go`, `generation_test.go`, `serverpanes_test.go`, `windowtarget_test.go`).
   - G2 asks that "a rule that needs its corners tested moves into a pure part tested by table rows at tier 0", following PATTERN-fabric-core's rule split. The diff moves no rule into a pure part.
   - The new tier-0 rows drive the same I/O-performing `Engine` methods through the fake tmux. Those methods are `AttachArgv`, `listReconcilePanesLocked`, `repairNames`, `adoptPaneGenerationLocked`, `ListServerPanes`/`SessionStrands` and `strandWindowTarget`.
   - Nothing in the diff or the commit messages records why the split was skipped, and there is no `Pattern-Departure:` trailer.
   - Evidence: decision-record.md:29-32; diff pieces 003 lines 307-457, 004 lines 191-329 and 610-726, 005 lines 327-543, 006 lines 1-142 and 617-709.

2. MEDIUM · decision · `_lym/landing/summary.md:44`.
   - A1 fixes the before side on `8808bc6de`. The change description states "The before side ran on `062712a75`" and gives no reason for the move.
   - Commits `17021a0ea` and `062712a75`, which sit between the two, change test pin counts. The move may be sound, but it is an unrecorded departure from the added entry.
   - Fix: name the departure and its cause in the description, or re-measure on `8808bc6de`.
   - Evidence: decision-record.md:45; summary.md:44; git log of the range.

3. MEDIUM · scope · `_lym/landing/summary.md:39-54`.
   - A1 asks for "one check run after" and caps reruns at one per package and side. The Measurements section reports three before runs and three after runs only.
   - It reports no check run, and does not say whether a rerun was taken or why.
   - Evidence: decision-record.md:45; summary.md:41-54.

4. LOW · scope · `_lym/landing/summary.md:51-54`.
   - G2 asks that the `package_budget_exempt` row be lowered or removed and reported to the orch, which edits it from the prime.
   - The description concludes "neither package needs its own budget exemption" but does not say that this was reported to the orch, or which rows the orch should remove.
   - Evidence: decision-record.md:24 and 34; summary.md:51-54.

I made no tool calls; everything above came from the inherited context. I created no throwaway repositories.

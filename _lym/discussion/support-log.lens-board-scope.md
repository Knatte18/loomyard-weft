```yaml
lens: board-scope
outcome: reported
```

Task: board-scope lens review of the test-cut-shuttle decision record and support log.

**Findings**

1. **MEDIUM, class `decision` (Open risks / D4, D6).** The open risk on `tent-policy-agent-cache` understates the conflict. That task's record ties its acceptance criteria to named tests and rows in `internal/shuttleengine/tenter_test.go`, and this cut may fold or rename them. Those are `TestRunner_StartsSessionsInTenter` with its rows `ARefusedStartStartsNoSession` and `SwitchOffStartsOutsideAnInstalledTenter`, plus `TestTentAccount` and `TestCodeRunConfinement`.
   - If this run lands first and folds those tests, the other run's plan and review point at tests that are gone.
   - If the other run lands second, it adds rows to files this cut has rewritten.
   - Evidence: lines 285–303 of the tent-policy-agent-cache decision record. They name those tests and rows as the homes for its D3, D10 and D13 rows, all tier 0.
   - Question for the parent: should `test-cut-shuttle` depend on `tent-policy-agent-cache` with `lym board set-deps`, so the tent family is cut after it lands? Or should the cut keep those test names as the tables' homes?
   - The record should state that the other run's criteria name these tests, so the parent can weigh it.

2. **LOW, class `decision` (Scope Out / D1).** The record leaves out `internal/shuttleengines`, `internal/shuttleparity` and `internal/shuttlecli`, and no other `test-cut` entry covers them. `test-cut-cli-misc` names cmd/lym, drift, farmserve, orch and beam. So the project's "across the codebase" aim leaves those packages uncut. That fits this entry's touch path, so it is no contradiction. It is a gap in the project's coverage for the parent to note, perhaps as a board note in `test-cut`.
   - Evidence: the `test-cut-cli-misc` title and body; the `test-cut` project body.

**Goal points of the entry**
- Map each package's rules: met (exploration, D2's family list).
- Move each rule into a pure function in the package or a core beside it: met (D2), with the bounded exception in D3.
- One shared rig per package and a few broad flows: met (D4, D5).
- Delete narrow tests, lower-package re-checks, wording and past-finding pins: met (D6).
- Delete helpers and fixtures nothing uses: met (D6).
- A fold-only package is planned lightly: met (`bashlookup`, D1).
- Done when, no rule left untested: met (D6 Review criterion).
- Done when, test lines and tier1 git calls before and after: met (D7, Constraints table).
- Done when, every gate passes: met (D1 criterion).
- How to run it, one subagent per package: met (Notes for the plan writer).

**Entries, peers and parent commits checked**
- `tent-policy-agent-cache`: conflict (finding 1).
- `git-reads-in-process`, `loomcli-pair-beam-git-cut`, `baseline-stale-branch`: none. Their changed paths are outside `internal/shuttleengine`. `baseline-stale-branch` edits `pattern/PATTERN-test-speed.md`, which is text only, and the record cites it only as a constraint.
- Other `test-cut` entries (webster, reed, board/creel/slack, gate-report, loom/plan, landing/fabric, dobby/batten, shed, cli-misc): none own `internal/shuttleengine`.
- `cold-restore-sent-bytes`, `dobby-pass-*`, `finalize-read-sharing`, `fixture-pair-add-cheap`: none.
- Parent commits: `lym loom peers` lists none.

**Decision notes**: no `Decision for test-cut-shuttle:` note exists on the board, and the record has no `Added after Discussion` entries.

**Tool calls**
- `lym board get test-cut-cli-misc`: to check whether another project entry owns the shuttle sibling packages. My context had only its title.
- grep of the tent-policy-agent-cache decision record: to see which shuttleengine tests its acceptance criteria name. My context had only its plan's file list.

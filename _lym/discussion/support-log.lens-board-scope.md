```yaml
lens: board-scope
outcome: reported
```

Lens: board-scope. I checked the record against the board: this task's entry, the project's other tasks, the run's peers and any decision notes for this task.

**Findings**

1. **LOW (D9).** Other runs' landings can skew the before figure for git calls.
   - Evidence: D9 takes the tier1 git-call "before" figure from the package's baseline, but the "after" figure from the change's own run. `git-reads-in-process` is at Code-Burler-Fix and moves the fabric engine's and loomcli's production git reads in process. `baseline-stale-branch` changes how baselines are judged. If either lands between this run's merge base and its measurement, the difference also counts that landing's effect on webster tests that call fabric verbs.
   - Fix: take both figures on the same base. For example, measure "before" on the merge base the change is rebased onto, or state which landings fall between the two figures.
   - Class: consistency.

No other contradiction with the board.

**Goal points of the entry**
- Map each package's rules: met by D2.
- Move rules into pure functions with table tests: met by D1 and D2. The entry allows a core package beside the packages.
- One shared rig per package and a few broad flows: met by D4, D5 and D6.
- Delete tests that rows or flows cover, tests that re-check a lower package's rule, and wording and past-finding pins: met by D7.
- Delete unused helpers and fixtures: met by D4.
- Done when no rule is left untested: met by D7 and the acceptance criteria.
- Done when the change description gives test lines and tier1 git calls before and after: met by D9, subject to the finding above.
- Done when every gate passes: met by an acceptance criterion.
- Hand each package to its own subagent: met in the notes for the plan writer.

**Entries, peers and parent commits checked**
- `test-cut` (project P4): no conflict. The record follows the method shared by the project's tasks.
- `test-cut-shed`: no conflict. It touches only shed packages, not the `shedfake` kit the record's constraint names.
- `test-cut-gate-report`: no conflict. It covers `gatecli` and `reportengine`, not the webster packages.
- `baseline-stale-branch`: no design conflict. Its change to `internal/webstercli/verify.go` is a text overlap, and the record already lists it under open risks. Its baseline-judging fix complements D9.
- `git-reads-in-process`: no conflict with the design; see the finding.
- `test-cut-shuttle`, `test-cut-reed` and `test-cut-board-creel-slack`: no conflict. Each cuts other packages, and none has a decision record yet. A new PATTERN line in each is shared bookkeeping, which this lens does not raise.
- `loomcli-pair-beam-git-cut` and `tent-policy-agent-cache`: no conflict. Their changed paths miss the webster packages.
- Parent commits: `lym loom peers` lists none.

**Decision notes:** the board holds no `Decision for test-cut-webster:` note and the record has no `Added after Discussion` entry. All of them were reachable.

**Tool calls**
- `lym board get test-cut-shed`: to see whether its touches reach `shedfake` or websterengine. My context held only its title.
- `lym board get test-cut-gate-report`: to see whether its touches overlap the verify gate. My context held only its title.
- `lym board get baseline-stale-branch`: to judge its interaction with D9 and with `internal/webstercli/verify.go`. My context held only its title and changed paths.

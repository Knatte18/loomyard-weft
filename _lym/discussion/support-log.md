# Support log — test-cut-shed

## Interview

Autonomous run: no operator answered; every pick below is an auto-pick recorded in the question ledger.

### Turn 1 — exploration

Six subagents mapped one package each: its families, flow-driven decisions, rigs, tier1 tests, duplicates and doc citations.
Findings that shaped the design:

- Almost every test is `tier0`; the git cost sits in `shedengine`'s takeover and replay tests and `loomshed`'s git gates.
- `sheddriver` already routes its loop through pure functions; its settle table drives the whole loop instead.
- `shedrecipe` has a conformance sweep over every registry name that already covers the per-row unknown-key tests.
- `pattern/PATTERN-run-fsm.md` names two `shedengine` tests; `pattern/PATTERN-shed-driver.md` names `shedverbs` test files.
- The redundancy report gives little ground for the cut: `shedadapters` has no candidates, most tests of the other packages are listed as unclassifiable,
  `sheddriver` has no section, and several sections name tests that no longer exist.

### Turn 2 — design

The peer record of `test-cut-shuttle` was read for the project's shared shape, and this record follows it: rule moves (D2), rig (D3), flows (D4), delete and keep lists (D5), figures (D7), names (D8).
D6 was added because this task's packages, unlike the shuttle's, carry thousands of `tier1` git calls.

### Turn 3 — lens review

Six forks reviewed the record; every fork returned a report.

- interactions 1, walkthrough 2, bound-breaker 2 (merged): D4's single takeover flow contradicted D5's three kept names — fixed; D4 now keeps the three and folds the other two as rows.
- interactions 2: envelope checks could leave the files `PATTERN-shed-driver` names — fixed in D4 and D5 and its criterion.
- interactions 3: CPU time past its allowance had no way out but a raise — fixed in D6.
- interactions 4: the beat case had no stated home — fixed; it moves into the waiter flow.
- interactions 5: strict "fewer top-level tests" could fail a pure fold — fixed; the D1 criterion asks fewer lines and no more tests.
- existing-paths 1: the tree-sitter link guard lists `loomshed` — fixed; D4 keeps a gate flow on the slotted index, with a criterion.
- existing-paths 2: moved code could escape a watch guard — fixed with D2's bound that a moved function makes no gate, verify, git or file call.
- existing-paths 3: the MultiLLM ordering guard could be folded away — fixed; D4 names it as a row.
- walkthrough 1: costs read hub-wide — fixed; D7 reads `--slug test-cut-shed`.
- bound-breaker 3: a cached call prints no cost — fixed; D7 counts a row only when measured after the call's start.
- walkthrough 3: the arming refusal test had no fate — fixed; D5 keeps it and D4 names it.
- bound-breaker 1: a file under the cap must lose its ratchet entry — fixed in D2 and its criterion.
- bound-breaker 4: settle cases decided in fact functions — fixed; D2 names the function that decides each case.
- board-scope 1: the peer `test-cut-dobby-batten` relies on a `shedengine` test — fixed with an Open risks line.
- leanness 1 and 2: Open risks lines restating D5 or predicting a pass — fixed; both cut.
- leanness 3: redundancy narrative in Constraints — fixed; moved to turn 1.
- leanness 4: seam clause repeating D5 — fixed; cut.
- leanness 5: D3 rationale narrative — fixed; shortened.
- leanness 6: snapshot table note — rejected; the lens itself asked no change.

## Rejected alternatives

- Move the shed rules into a new core package beside each, as `fabriccore` does: rejected; the entry allows the package itself, and a new package per shed package adds import edges for little gain.
- Cut by the redundancy report's removable sets alone: rejected; the report has no candidates for the largest package and is stale.
- Leave the `tier1` takeover tests whole: rejected; they hold most of the git cost and fold into one flow while keeping the two cited names.
- Drop the loop process-tree tests as narrow: rejected; they guard leaked processes, which counts as critical under the test economy.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 (auto-pick): split per package or one design? Picked one design applied per package (D1), so the plan can hand each to a subagent.
- Q2 (auto-pick): where moved rules go? Picked an unexported function in the same package (D2), matching the peer `test-cut-shuttle`.
- Q3 (auto-pick): one rig per package, folding `shedfake` use but not editing the kit (D3); the kit is shared outside this task.
- Q4 (auto-pick): bound the cut by cost (D6): no baseline raise and no rise in `tier1` git calls or processes.
- Q5 (resolved by reading): which tests docs cite — the two `shedengine` tests in `PATTERN-run-fsm` and the `shedverbs` envelope files in `PATTERN-shed-driver`; both kept (D5).

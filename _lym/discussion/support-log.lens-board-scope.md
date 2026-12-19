```yaml
lens: board-scope
outcome: reported
```

The record fits the board: every goal and done-when point of the entry is met, and no conflict with another entry, peer run or parent commit turned up. I have one LOW finding.

**Findings**

1. LOW, scope, `## Notes for the plan writer`: the entry's "How to run it" point is not carried into the record.
   - The entry says: "The change is wide: hand each package to its own subagent in the plan's batches."
   - The plan writer reads only the decision record, so the instruction is lost unless the Notes keep it.
   - The Notes split `loomcli` by family and order the rig cards first, but they never say each package goes to its own subagent in the plan's batches.
   - Fix: add one Notes line saying each package is its own batch, handed to its own subagent.

**Goal points of the entry**

- Map each package's rules (decisions now proven through a real hub or git): met by D1 and D2.
- Move each rule into a pure function with a table test, in the package or a core beside it: met by D2, with `loomcore` as `loomcli`'s core.
- One shared rig per package and a few broad flows: met by D3 and D4.
- Delete narrow tests the rows and flows cover, re-checks of a lower package, and wording or past-finding pins: met by D5.
- Delete helpers and fixtures left unused: met by D5.
- A package needing no rule move gets only a fold: met by D1 and D2.
- Done when no rule is left untested: met by D5 and the Review D5 criterion, which names each deleted test's new home.
- Done when the change description gives per-package test lines and `tier1` git calls before and after: met by D6.
- Done when every gate passes: met by the D1 criterion.
- How to run it (a subagent per package): not met; see finding 1.

**Entries, peers and parent commits checked**

- `test-cut` (project): the record follows its method. No conflict.
- `git-reads-in-process`: its changed paths touch none of the six packages. Its effect on the git-call figures is handled by D6 and Open risks. No conflict.
- `test-growth-guard`: lands later, and this cut only lowers the baselines it reads. No conflict.
- `test-cut-shed` record: its kept `loomshed` plan gate flow uses `planglyph`'s slotted index. D4 and D5 keep `planglyph`'s exported API, so no conflict.
- `test-cut-webster` record: it names `internal/loomcli/cli.go` and `internal/loomcli/builderbudget_test.go` only as references or models, and keeps `shedfake` and `envkit`. No conflict.
- `test-cut-shuttle`, `test-cut-reed`, `test-cut-dobby-batten`, `test-cut-board-creel-slack`, `test-cut-cli-misc`, `test-cut-landing-fabric`, `tent-policy-agent-cache`: their touch lists or changed paths are disjoint from the six packages and `loomcore`. No conflict.
- Parent commits: `lym loom peers` lists none.
- `internal/loomcore` is outside the entry's touch list, but the entry allows "a core package beside it", so this is no contradiction.

**Decision notes**

`lym board list` shows no `Decision for test-cut-loom-plan:` note, and the record has no `Added after Discussion` entries. None were left unread.

**Further tool calls**

1. Grepped the `test-cut-webster`, `test-cut-shed`, `test-cut-dobby-batten` and `test-cut-board-creel-slack` decision records for this task's packages. My context held only partial greps of these peer records.
2. Read the `test-cut-webster` D3 passage and the `test-cut-shed` D4 passage that cite `loomcli` and `planglyph`, to judge whether either conflicts. My context lacked those spans.
